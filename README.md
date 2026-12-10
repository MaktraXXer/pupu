# Однодневный форвард RUONIA
def forward_1d(t):
    d = 1 / 365
    return (ZCYC(t+d)*(t+d) - ZCYC(t)*t) / d


days = np.arange(1, round(FORECAST_MONTHS * DT * 365) + 1)
t_daily = (days - 1) / 365

market_curve_daily = pd.DataFrame({
    'day': days,
    'tenor': days / 365,
    'zero_rate': ZCYC(days / 365),
    'forward_1d': forward_1d(t_daily)
})

display(market_curve_daily.round(6))

plt.figure(figsize=(14, 4))
plt.plot(days/365, market_curve_daily.zero_rate*100,
         '--', label='Zero OIS')
plt.plot(days/365, market_curve_daily.forward_1d*100,
         label='Однодневный форвард OIS RUONIA')

plt.axvline(10, linestyle=':', color='gray')
plt.title('Рыночная форвардная кривая RUONIA')
plt.xlabel('Горизонт, лет')
plt.ylabel('% годовых')
plt.ylim(10, 20)
plt.yticks(np.arange(10, 21, 2))
plt.legend()
plt.grid(alpha=0.3)
plt.show()
