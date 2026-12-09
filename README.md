def plot_forecast(paths, params, title):
    paths = np.asarray(paths, dtype=float)
    stats = forecast_statistics(paths)
    months = stats.month.to_numpy()

    rng = np.random.default_rng(42)
    sample_columns = rng.choice(
        paths.shape[1],
        size=min(100, paths.shape[1]),
        replace=False
    )

    plt.figure(figsize=(16, 6))

    # Отдельные сценарии
    for col in sample_columns:
        plt.plot(months, paths[:, col]*100,
                 alpha=0.18, linewidth=0.8)

    # Диапазон 90% сценариев
    plt.fill_between(
        months, stats.p05*100, stats.p95*100,
        color='tab:blue', alpha=0.20,
        label='90% сценариев'
    )

    # Средняя траектория
    plt.plot(
        months, stats['mean']*100,
        color='tab:blue', linewidth=2.5,
        label='Среднее по сценариям'
    )

    plt.title(title)
    plt.xticks(np.arange(0, months[-1]+1, 36))
    plt.xlabel('Горизонт, месяцев')
    plt.ylabel('RUONIA, %')
    plt.grid(True)
    plt.legend(loc='upper right')
    plt.tight_layout()
    plt.show()

    return stats


stats_hist = plot_forecast(
    X, P_HIST, 'Monte-Carlo прогноз RUONIA — CIR++'
)
