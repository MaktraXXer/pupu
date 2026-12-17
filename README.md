a, theta, sigma = P_HIST

# Восстанавливаем базовый CIR из исходных сценариев
phi_ois, x0 = cirpp_phi(t, *P_HIST)

if np.any(X <= EPS):
    raise ValueError('Исходные сценарии содержат обрезанные ставки.')

X_cir = X - phi_ois[:, None]

# Мгновенный форвард CIR
h = np.sqrt(a**2 + 2*sigma**2)
e = np.exp(-h*t)
den = 2*h*e + (a+h)*(1-e)

f_cir = 2*a*theta*(1-e)/den + x0*4*h**2*e/den**2

# Новая компонента сдвига CIR++
phi_cb = f_cb - f_cir

# Новые сценарии CIR++
X_A = X_cir + phi_cb[:, None]


def show_cb_forecast(paths, discount, title, filename):

    # Обратный переход из непрерывного начисления
    ks_paths = 365 * np.expm1(paths / 365)

    mean = ks_paths.mean(axis=1)
    p05, p95 = np.quantile(ks_paths, [0.05, 0.95], axis=1)

    # Воспроизведение кривой дисконтирования
    df_mc = np.r_[1, np.exp(
        -np.cumsum(paths[:-1]*DT, axis=0)
    ).mean(axis=1)]

    zero_error = (
        np.log(discount[1:]/df_mc[1:]) / t[1:]
    ) * 10000

    print(f'Условие Феллера: {2*a*theta > sigma**2}')
    print(f'Коэффициент Феллера: {2*a*theta/sigma**2:.4f}')
    print(f'Минимальная ставка: {ks_paths.min()*100:.2f}%')
    print(f'Доля отрицательных ставок: {(ks_paths < 0).mean():.4%}')
    print(f'Средняя ошибка zero-кривой: {np.abs(zero_error).mean():.2f} б.п.')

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
            'DF_MC': df_mc
        }).to_excel(writer, sheet_name='curve', index=False)

    return ks_paths


KS_A = show_cb_forecast(
    X_A,
    df_cb,
    'MONTE-CARLO CIR++ — прогноз ЦБ, вариант А',
    'Monte_Carlo_CB_A.xlsx'
)
