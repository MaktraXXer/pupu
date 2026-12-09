Из котировок OIS методом бутстрэппинга строится непрерывная
бескупонная кривая, на основе которой рассчитывается рыночная
форвардная траектория краткосрочной ставки RUONIA.

Эта траектория используется для согласования модели CIR++
с текущими рыночными котировками.

После 10 лет, ввиду отсутствия котировок большей срочности,
рыночная бескупонная ставка предполагается постоянной.

ois = ois_quotes.copy()

ois['term'] = ois['term'].str.upper().str.extract(r'(\d+[WMY])', expand=False)
ois = ois.set_index('term').loc[TERMS].reset_index()
ois['tenor'] = TENORS

display(ois[['term', 'ois_rate']].round(6))

plt.figure(figsize=(12, 4))
plt.plot(ois['tenor'], ois['ois_rate'] * 100, marker='o')
plt.title('Исходные котировки OIS MID')
plt.ylabel('% годовых')
plt.xlabel('Срок, лет')
plt.grid()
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

# Мгновенная рыночная форвардная ставка
def f_market(t):
    h = 1e-6
    return ZCYC(t) + t * (ZCYC(t+h) - ZCYC(t-h)) / (2*h)

ois['forward'] = f_market(ois['tenor'].to_numpy())

display(ois[['term', 'ois_cont', 'forward']].round(6))

t = np.linspace(0, 30, 361)

plt.figure(figsize=(12, 4))
plt.plot(t, ZCYC(t)*100, label='Zero OIS')
plt.plot(t, f_market(t)*100, label='Рыночный форвард')
plt.title('Рыночная кривая для CIR++')
plt.xlabel('Срок, лет')
plt.ylabel('% годовых')
plt.legend()
plt.grid()
plt.show()

def ois_df(t):
    return np.exp(-ZCYC(t) * t)

display(ois[['term', 'tenor', 'ois_rate', 'ois_cont', 'df']].round(6))

plt.figure(figsize=(12, 4))
plt.plot(t, ois_df(t))
plt.title('Кривая дисконт-факторов OIS')
plt.xlabel('Срок, лет')
plt.ylabel('Дисконт-фактор')
plt.grid()
plt.show()
