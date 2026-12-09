### 3.2. Проверка рыночной согласованности CIR++

В теоретической модели CIR++ должно выполняться условие:

$$
P^M(0,T)=\mathbb{E}^Q\left[e^{-\int_0^T r_s ds}\right]
$$

Для проверки строим 20 000 дополнительных сценариев Monte Carlo,
рассчитываем по ним дисконт-факторы и восстанавливаем
модельную бескупонную кривую.

Сравниваем полученную кривую с исходной OIS и количественно
оцениваем погрешность симуляции в базисных пунктах.

Расхождения могут возникать вследствие месячного шага
моделирования и случайной погрешности Monte Carlo.

После 10 лет сравнение проводится с экстраполированной OIS-кривой.

def check_curve(params, n_sim=CHECK_N_SIM):
    paths, info = MC_simulations(
        FORECAST_MONTHS, n_sim, *params,
        seed=FORECAST_SEED+1, diagnostics=True
    )

    months = np.arange(1, len(paths))
    times = months * DT

    # Восстановление бескупонной кривой из сценариев
    dfs = np.exp(-np.cumsum(paths[:-1]*DT, axis=0))
    mean_df = dfs.mean(axis=1)
    z_mc = -np.log(mean_df)/times

    # Стандартная ошибка Monte Carlo
    se_df = dfs.std(axis=1, ddof=1)/np.sqrt(n_sim)
    se_zero_bp = se_df/(times*mean_df)*10000

    check = pd.DataFrame({
        'year': times,
        'OIS zero, %': ZCYC(times)*100,
        'MC zero, %': z_mc*100,
        'error, bp': (z_mc-ZCYC(times))*10000,
        'MC SE, bp': se_zero_bp
    })

    plt.figure(figsize=(14, 5))
    plt.plot(months, ZCYC(times)*100,
             label='Рыночная Zero OIS', lw=2)
    plt.plot(months, z_mc*100,
             label='Zero из Monte Carlo', ls='--')

    plt.axvline(120, color='gray', ls=':')
    plt.title('Проверка рыночной согласованности CIR++')
    plt.xlabel('Горизонт, месяцев')
    plt.ylabel('Бескупонная ставка, %')
    plt.legend()
    plt.grid(alpha=0.3)
    plt.tight_layout()
    plt.show()

    display(check.iloc[[2,5,11,23,35,59,119,359]].round(4))

    errors = check.loc[check.year.between(0.25, 10), 'error, bp']

    print('Максимальная ошибка, б.п.:', round(errors.abs().max(), 3))
    print('Средняя абсолютная ошибка, б.п.:', round(errors.abs().mean(), 3))
    print('RMSE, б.п.:', round(np.sqrt((errors**2).mean()), 3))

    print('Диагностика симуляции:', info)

    return check


curve_check = check_curve(P_HIST)
