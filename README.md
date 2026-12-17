cb = pd.read_excel('Прогноз ЦБ 23.10.2026.xlsx')
cb = cb.set_index('Дата').sort_index()

months = np.arange(len(X))
t = months * DT

dates = pd.DatetimeIndex([
    REPORT_DATE + pd.DateOffset(months=int(m))
    for m in months
])

ks_cb = cb['Ключ'].reindex(
    dates, method='ffill'
).fillna(0.14).to_numpy()

ks_cb[0] = 0.14

# Форвардная ставка в непрерывном начислении
f_cb = 365 * np.log1p(ks_cb / 365)

# Синтетическая кривая дисконт-факторов
df_cb = np.r_[1, np.exp(-np.cumsum(f_cb[:-1]*DT))]

plt.figure(figsize=(14, 4))
plt.step(months, ks_cb*100, where='post', label='Прогноз КС ЦБ')
plt.title('Прогноз ключевой ставки ЦБ')
plt.xlabel('Горизонт, месяцев')
plt.ylabel('КС, %')
plt.legend()
plt.show()
