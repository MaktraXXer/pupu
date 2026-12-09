def plot_forecast(paths, params, title):
    stats = forecast_statistics(paths)
    months = stats.month.to_numpy()

    plt.figure(figsize=(14, 5))
    plt.fill_between(
        months, stats.p05*100, stats.p95*100,
        alpha=0.2, label='90% сценариев (P05–P95)'
    )
    plt.plot(months, stats['mean']*100,
             lw=2, label='Среднее по сценариям')

    plt.title(title)
    plt.xlabel('Горизонт, месяцев')
    plt.ylabel('RUONIA 1M, %')
    plt.legend()
    plt.tight_layout()
    plt.show()

    return stats

stats_hist = plot_forecast(
    X, P_HIST, 'MONTE-CARLO прогноз RUONIA 1M - CIR++'
)

-----

months = stats_hist.month.to_numpy()

phi, _, _, _, mean_x = cir_marginal(months*DT, P_HIST)

analytic_mean = mean_x + phi

plt.figure(figsize=(14, 5))
plt.plot(months, stats_hist['mean']*100, label='Среднее Monte Carlo')
plt.plot(months, stats_hist.p50*100, '--', label='Медиана Monte Carlo')
plt.plot(months, analytic_mean*100, ':', label='Аналитическое среднее CIR++')

plt.title('Сравнение оценок RUONIA')
plt.xlabel('Горизонт, месяцев')
plt.ylabel('RUONIA 1M, %')
plt.legend()
plt.tight_layout()
plt.show()


---

points = [1, 3, 6, 12, 24, 36, 60, 120, 240, 360]

table = stats_hist.assign(analytic_mean=analytic_mean)
table = table.set_index('month')
table = table.loc[table.index.intersection(points)]*100

display(table.rename(columns={
    'mean': 'Среднее, %',
    'std': 'Ст. отклонение, п.п.',
    'p05': 'P05, %',
    'p50': 'Медиана, %',
    'p95': 'P95, %',
    'analytic_mean': 'Аналитическое среднее, %'
}).round(3))
