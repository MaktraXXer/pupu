TERMS = ['1W', '2W', '1M', '2M', '3M', '6M', '9M', '1Y', '2Y',
         '3Y', '4Y', '5Y', '6Y', '7Y', '8Y', '9Y', '10Y']

TENORS = np.array([
    7/365, 14/365, 1/12, 2/12, 3/12, 6/12, 9/12,
    1, 2, 3, 4, 5, 6, 7, 8, 9, 10
], dtype=float)

if DATA_MODE == 'sql':
    rate_hist, ois_quotes = load_sql_data()

elif DATA_MODE == 'csv':
    rate_hist = pd.read_csv(RUONIA_CSV)
    ois_quotes = pd.read_csv(OIS_CSV)

else:
    raise ValueError("DATA_MODE должен быть 'sql' или 'csv'")

rate_hist = rate_hist[['dt', 'ruonia']].copy()

rate_hist['dt'] = pd.to_datetime(rate_hist['dt']).dt.normalize()
rate_hist['ruonia'] = pd.to_numeric(rate_hist['ruonia'], errors='coerce')

rate_hist = (
    rate_hist.loc[rate_hist['dt'].between(HISTORY_START, REPORT_DATE)]
    .sort_values('dt')
    .reset_index(drop=True)
)

if rate_hist.empty:
    raise ValueError('История RUONIA отсутствует.')

if rate_hist['dt'].duplicated().any():
    raise ValueError('В RUONIA есть дубли дат.')

print(f'RUONIA: {len(rate_hist)} наблюдений')
print(f'Период: {rate_hist.dt.min().date()} — {rate_hist.dt.max().date()}')

display(rate_hist.tail())

(rate_hist.set_index('dt')['ruonia'] * 100).plot(
    title='История RUONIA',
    ylabel='Годовая ставка, %'
)

plt.tight_layout()
plt.show()
