def plot_forecast(paths, params, title):
    stats = forecast_statistics(paths)
    months = stats.month.to_numpy()

    fig, ax = plt.subplots(figsize=(14, 5))

    ax.fill_between(
        months, stats.p05*100, stats.p95*100,
        color='#9DB5C9', alpha=0.4,
        label='90% сценариев'
    )

    ax.plot(
        months, paths[:, :100]*100,
        color='#7894AA', alpha=0.10, lw=0.5
    )

    ax.plot(
        months, stats['mean']*100,
        color='#2F6497', lw=1.8,
        label='Среднее по сценариям'
    )

    ax.set_title(title, fontsize=11)
    ax.set_xlabel('Горизонт, месяцев', fontsize=10)
    ax.set_ylabel('RUONIA, %', fontsize=10)

    ax.set_xlim(0, months[-1])
    ax.set_ylim(0, 40)

    ax.set_xticks(np.arange(0, months[-1]+1, 36))
    ax.set_yticks(np.arange(0, 41, 5))

    ax.grid(True, color='gray', alpha=0.35, lw=0.6)
    ax.legend(loc='upper right', fontsize=9)
    ax.tick_params(labelsize=9)

    plt.tight_layout()
    fig.savefig('CIRPP_forecast.png', dpi=300, bbox_inches='tight')
    plt.show()

    return stats


stats_hist = plot_forecast(
    X, P_HIST, 'Monte-Carlo прогноз RUONIA — CIR++'
)
