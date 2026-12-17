from scipy.optimize import brentq

a, theta, sigma = P_HIST
_, x0 = cirpp_phi(t, *P_HIST)


# Точное моделирование базового CIR
def simulate_cir(n_sim, seed):
    rng = np.random.default_rng(seed)

    e = np.exp(-a*DT)
    c = sigma**2 * (1-e) / (4*a)
    nu = 4*a*theta / sigma**2

    paths = np.empty((len(t), n_sim))
    paths[0] = x0

    for i in range(1, len(t)):
        nc = e * paths[i-1] / c
        paths[i] = c * rng.noncentral_chisquare(nu, nc)

    return paths


# 20 000 сценариев для калибровки сдвига
X_cal = simulate_cir(20000, FORECAST_SEED + 1)

weights = np.full(X_cal.shape[1], 1/X_cal.shape[1])
phi_cb = np.empty(len(t))

for i in range(len(t)):

    target = np.exp(-f_cb[i]*DT)
    x = X_cal[i]

    def objective(phi):
        r = np.maximum(x + phi, 0)
        return np.sum(weights * np.exp(-r*DT)) - target

    # Подбор сдвига с учётом нижней границы
    phi_cb[i] = brentq(
        objective,
        -x.max() - EPS,
        f_cb[i] - x.min() + EPS
    )

    r = np.maximum(x + phi_cb[i], 0)

    weights *= np.exp(-r*DT)
    weights /= weights.sum()


# Финальные 1000 независимых сценариев
X_cir = simulate_cir(FORECAST_N_SIM, FORECAST_SEED)

X_A = np.maximum(X_cir + phi_cb[:, None], 0)


def show_cb_forecast(paths, discount, title, filename):

    ks_paths = 365 * np.expm1(paths/365)

    mean = ks_paths.mean(axis=1)
    p05, p95 = np.quantile(ks_paths, [0.05, 0.95], axis=1)

    df_mc = np.r_[1, np.exp(
        -np.cumsum(paths[:-1]*DT, axis=0)
    ).mean(axis=1)]

    zero_error = (
        np.log(discount[1:]/df_mc[1:]) / t[1:]
    ) * 10000

    print(f'Условие Феллера: {2*a*theta > sigma**2}')
    print(f'Коэффициент Феллера: {2*a*theta/sigma**2:.4f}')
    print(f'Минимальная ставка: {ks_paths.min()*100:.2f}%')
    print(f'Доля нулевых ставок: {(ks_paths == 0).mean():.4%}')
    print(f'Доля отрицательных ставок: {(ks_paths < 0).mean():.4%}')
    print(f'Ошибка zero-кривой: {np.abs(zero_error).mean():.2f} б.п.')

    plt.figure(figsize=(14, 5))

    plt.plot(months, ks_paths[:, :100]*100,
             color='steelblue', alpha=0.08, lw=0.7)

    plt.fill_between(months, p05*100, p95*100,
                     alpha=0.2, label='90% сценариев (P05–P95)')

    plt.plot(months, mean*100,
             lw=2, label='Среднее по сценариям')

    plt.plot(months, ks_cb*100, '--',
             color='orange', label='Прогноз ЦБ')

    plt.title(title)
    plt.xlabel('Горизонт, месяцев')
    plt.ylabel('Ключевая ставка, %')
    plt.legend()
    plt.tight_layout()
    plt.show()

    with pd.ExcelWriter(filename) as writer:

        pd.DataFrame(ks_paths).to_excel(
            writer, sheet_name='paths'
        )

        pd.DataFrame({
            'date': dates,
            'KS_CB': ks_cb,
            'DF_target': discount,
            'DF_MC': df_mc,
            'phi': phi_cb
        }).to_excel(writer, sheet_name='curve', index=False)

    return ks_paths


KS_A = show_cb_forecast(
    X_A,
    df_cb,
    'MONTE-CARLO — прогноз ЦБ, вариант А',
    'Monte_Carlo_CB_A.xlsx'
)



X_B = X_A.copy()

df_ois = ois_df(t)

KS_B = show_cb_forecast(
    X_B,
    df_ois,
    'MONTE-CARLO — прогноз ЦБ, вариант Б',
    'Monte_Carlo_CB_B.xlsx'
)
