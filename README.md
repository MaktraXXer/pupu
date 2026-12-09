def prepare_history(history):
    history = history.dropna(subset=['dt', 'ruonia']).sort_values('dt')

    rates = history.ruonia.to_numpy(float)
    days = history.dt.diff().dt.days.to_numpy()[1:]

    prev, nxt = rates[:-1], rates[1:]
    ok = np.isfinite(prev) & np.isfinite(nxt) & (prev > 0) & (nxt > 0) & (days > 0)

    if ok.sum() < 10:
        raise ValueError('Недостаточно наблюдений RUONIA')

    return prev[ok], nxt[ok], days[ok] / 365


# Exact MLE: отрицательный логарифм правдоподобия CIR
def cir_nll(params, data):
    a, theta, s = params
    prev, nxt, delta_t = data

    if min(params) <= 0 or not np.isfinite(params).all():
        return 1e50

    c = s**2 * (-np.expm1(-a * delta_t)) / (4 * a)
    nu = 4 * a * theta / s**2
    nc = prev * np.exp(-a * delta_t) / c

    ll = ncx2.logpdf(nxt / c, nu, nc) - np.log(c)

    return float(-ll.sum()) if np.isfinite(ll).all() else 1e50


# Условие Феллера
def feller(params):
    a, theta, s = params
    return 2 * a * theta - s**2


# Параметризация с автоматическим выполнением Феллера
def pack_history(params):
    a, theta, s = params
    share = np.clip(s / (0.999999 * np.sqrt(2*a*theta)), 1e-6, 1-1e-6)
    return np.array([np.log(a), np.log(theta), logit(share)])


def unpack_history(raw):
    a, theta = np.exp(raw[:2])
    s = 0.999999 * np.sqrt(2*a*theta) * expit(raw[2])
    return np.array([a, theta, s])


# Калибровка с несколькими стартовыми приближениями
def calibrate_history(data, n_starts=N_STARTS_HISTORY, seed=RANDOM_SEED):
    prev, nxt, delta_t = data
    rng = np.random.default_rng(seed)

    rho = np.clip(np.corrcoef(prev, nxt)[0, 1], 1e-4, 0.9999)

    a0 = np.clip(-np.log(rho) / delta_t.mean(), 0.01, 20)
    a0 = a0 if np.isfinite(a0) else 1.0

    theta0 = np.clip(prev.mean(), 1e-4, 2)
    s0 = np.clip(np.std((nxt-prev)/np.sqrt(prev*delta_t), ddof=1), 1e-4, 5)

    starts = [
        (a0*i, theta0*j, s0*k)
        for i in [0.25, 0.5, 1, 2, 4]
        for j in [0.7, 1, 1.3]
        for k in [0.5, 1, 1.5]
    ]

    while len(starts) < n_starts:
        a = np.exp(rng.uniform(np.log(0.01), np.log(20)))
        theta = theta0 * rng.uniform(0.4, 2)
        s = rng.uniform(0.1, 0.9) * np.sqrt(2*a*theta)
        starts.append((a, theta, s))

    bounds = [
        (np.log(1e-4), np.log(100)),
        (np.log(1e-4), np.log(2)),
        (-15, 15)
    ]

    rows = []

    for start in starts[:n_starts]:
        raw = pack_history(start)

        opt = minimize(
            lambda z: cir_nll(unpack_history(z), data),
            raw,
            method='L-BFGS-B',
            bounds=bounds,
            options={'maxiter': 10000, 'ftol': 1e-12, 'gtol': 1e-8}
        )

        params = unpack_history(opt.x)

        rows.append({
            'a': params[0],
            'theta': params[1],
            's': params[2],
            'nll': cir_nll(params, data),
            'start_nll': cir_nll(unpack_history(raw), data),
            'feller': feller(params),
            'success': opt.success,
            'iterations': opt.nit,
            'message': str(opt.message)
        })

    runs = pd.DataFrame(rows).sort_values('nll')
    valid = runs[runs.success & (runs.nll < 1e49) & (runs.feller > 0)]

    if valid.empty:
        raise RuntimeError('Не удалось откалибровать CIR')

    return valid.iloc[0].to_dict(), runs



    history_data = prepare_history(rate_hist)

best_history, all_history = calibrate_history(history_data)

opt_ats = {k: float(best_history[k]) for k in ['a', 'theta', 's']}
P_HIST = np.array(list(opt_ats.values()))

a, theta, s = P_HIST

CALIBRATION_HISTORY = dict(
    mode='historical',
    **opt_ats,
    p_a=a,
    p_theta=theta,
    risk_lambda=0.0,
    hist_nll=best_history['nll']
)

print(f'Успешные старты: {all_history.success.sum()} / {len(all_history)}')
print('opt_ats =', opt_ats)

display(all_history[all_history.success].head(5).round(8))

display(pd.DataFrame([{
    'a': a,
    'theta': theta,
    'sigma': s,
    'NLL': best_history['nll'],
    'Период полураспада, лет': np.log(2)/a,
    'Запас Феллера': feller(P_HIST),
    'Отношение Феллера': 2*a*theta/s**2,
    'Феллер выполнен': feller(P_HIST) > 0
}]).round(6))
