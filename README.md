### Построение рыночной кривой OIS

Котировки OIS MID предполагают выплаты в конце срока до года и ежегодные выплаты на сроках свыше года.


Из котировок OIS методом бутстрэппинга (с линейной интерполяцией между базовыми сроками) получаем дисконт-факторы и непрерывные бескупонные ставки ZCYC

Для согласования CIR++ с рынком используются мгновенные форварды, а для визуального сравнения с месячными сценариями RUONIA —
одномесячные форварды, отражающие рыночный ориентир ставки
на каждый будущий месяц.

Между рыночными точками применяется линейная интерполяция.
После 10 лет бескупонная ставка фиксируется.


ois = ois_quotes.copy()

ois['term'] = ois['term'].str.upper().str.extract(r'(\d+[WMY])', expand=False)
ois = ois.set_index('term').loc[TERMS].reset_index()
ois['tenor'] = TENORS

display(ois[['term', 'ois_rate']].round(6))

plt.figure(figsize=(12, 4))
plt.plot(ois['tenor'], ois['ois_rate']*100, marker='o')
plt.title('Исходные котировки OIS MID')
plt.xlabel('Срок, лет')
plt.ylabel('% годовых')
plt.ylim(10, 20)
plt.grid(alpha=0.3)
plt.show()

# Бутстрэппинг
ois['df'] = 1 / (1 + ois['ois_rate'] * ois['tenor'])

for i in range(8, len(ois)):
    k = ois.loc[i, 'ois_rate']
    ois.loc[i, 'df'] = (1 - k * ois.loc[7:i-1, 'df'].sum()) / (1 + k)

ois['ois_cont'] = -np.log(ois['df']) / ois['tenor']

# Непрерывная бескупонная ставка
def ZCYC(t):
    return np.interp(t, ois['tenor'], ois['ois_cont'])

# Мгновенный форвард для калибровки CIR++
def f_market(t):
    h = 1e-6
    return ZCYC(t) + t * (ZCYC(t+h) - ZCYC(t-h)) / (2*h)

# Одномесячный форвард для сравнения с Monte Carlo
def forward_1m(t):
    return (ZCYC(t+dt)*(t+dt) - ZCYC(t)*t) / dt

t = np.arange(360) / 12

market_curve = pd.DataFrame({
    'month': np.arange(1, 361),
    'tenor': t + dt,
    'zero_rate': ZCYC(t + dt),
    'forward_1m': forward_1m(t)
})

display(market_curve.round(6))

plt.figure(figsize=(14, 4))
plt.plot(t+dt, ZCYC(t+dt)*100, '--', label='Zero OIS')
plt.plot(t+dt, forward_1m(t)*100, label='Месячный форвард OIS')
plt.axvline(10, linestyle=':', color='gray')
plt.title('Рыночная форвардная кривая RUONIA')
plt.xlabel('Горизонт, лет')
plt.ylabel('% годовых')
plt.ylim(10, 20)
plt.yticks(np.arange(10, 21, 2))
plt.legend()
plt.grid(alpha=0.3)
plt.show()


def ois_df(t):
    t = np.asarray(t, dtype=float)
    return np.exp(-ZCYC(t)*t)

display(ois[['term', 'tenor', 'ois_rate', 'ois_cont', 'df']].round(6))

plt.figure(figsize=(12, 4))
plt.plot(t+dt, ois_df(t+dt))
plt.title('Рыночная кривая дисконт-факторов OIS')
plt.xlabel('Срок, лет')
plt.ylabel('Дисконт-фактор')
plt.ylim(0, 1)
plt.grid(alpha=0.3)
plt.show()
