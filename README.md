Сделаем ровно три блока. Сохраним параметры CIR, историческую волатильность и 1000 сценариев, но изменим их среднюю траекторию.

**Важный момент:** если варианты А и Б отличаются только дисконтированием, сами сценарии ставок будут одинаковыми. Дисконтирование влияет на оценку денежных потоков, а не на уже построенные траектории ставок.

## **1. Импорт прогноза ЦБ**

На дату оценки принимаем КС равной 14%. Далее используем помесячный прогноз из Excel.

```
cb = pd.read_excel('Прогноз ЦБ 23.10.2026.xlsx')cb = cb.set_index('Дата').sort_index()months = np.arange(len(X))t = months * DTdates = pd.DatetimeIndex([    REPORT_DATE + pd.DateOffset(months=int(m))    for m in months])ks_cb = cb['Ключ'].reindex(    dates, method='ffill').fillna(0.14).to_numpy()ks_cb[0] = 0.14plt.figure(figsize=(14, 4))plt.step(months, ks_cb*100, where='post')plt.title('Прогноз ключевой ставки ЦБ')plt.xlabel('Горизонт, месяцев')plt.ylabel('КС, %')plt.show()
```

## **2. Вариант А — прогноз ЦБ и дисконтирование по прогнозу ЦБ**

```
# Перенос сценариев на прогнозную траекторию ЦБX_A = X - X.mean(axis=1, keepdims=True) + ks_cb[:, None]# Дисконтирование по прогнозу КСDF_A = np.exp(-np.cumsum(ks_cb[:-1]*DT))def show_cb_forecast(paths, title):    a, theta, sigma = P_HIST    print(f'Условие Феллера: {2*a*theta > sigma**2}')    print(f'Коэффициент Феллера: {2*a*theta/sigma**2:.4f}')    print(f'Количество сценариев: {paths.shape[1]}')    print(f'Доля отрицательных ставок: {(paths < 0).mean():.4%}')    print(f'Волатильность сохранена: {np.allclose(paths.std(axis=1), X.std(axis=1))}')    p05, p95 = np.quantile(paths, [0.05, 0.95], axis=1)    plt.figure(figsize=(14, 5))    plt.plot(months, paths[:, :100]*100,             color='steelblue', alpha=0.07, lw=0.7)    plt.fill_between(months, p05*100, p95*100,                     alpha=0.2, label='90% сценариев (P05–P95)')    plt.plot(months, paths.mean(axis=1)*100,             color='darkblue', lw=2, label='Среднее по сценариям')    plt.title(title)    plt.xlabel('Горизонт, месяцев')    plt.ylabel('Ключевая ставка, %')    plt.legend()    plt.tight_layout()    plt.show()show_cb_forecast(X_A, 'MONTE-CARLO — прогноз ЦБ, вариант А')with pd.ExcelWriter('Monte_Carlo_CB_A.xlsx') as writer:    pd.DataFrame(X_A).to_excel(writer, sheet_name='paths')    pd.DataFrame({        'date': dates,        'KS': ks_cb,        'DF': np.r_[1, DF_A]    }).to_excel(writer, sheet_name='curve', index=False)
```

## **3. Вариант Б — прогноз ЦБ и дисконтирование по OIS**

```
# Сценарии ключевой ставкиX_B = X_A.copy()# Рыночные дисконт-факторы OISDF_B = ois_df(t)show_cb_forecast(X_B, 'MONTE-CARLO — прогноз ЦБ, вариант Б')with pd.ExcelWriter('Monte_Carlo_CB_B.xlsx') as writer:    pd.DataFrame(X_B).to_excel(writer, sheet_name='paths')    pd.DataFrame({        'date': dates,        'KS': ks_cb,        'DF': DF_B    }).to_excel(writer, sheet_name='curve', index=False)
```

### **Что получаем**

В обоих файлах:

- 361 строка — текущая ставка и 360 месяцев прогноза;
- 1000 столбцов сценариев **ключевой ставки**;
- средняя траектория соответствует прогнозу ЦБ;
- сохраняются исходные волатильность и зависимость между ставками разных периодов.

Различаются только дисконт-факторы на листе `curve`.

**Оговорка:** условие Феллера проверяется для базовой CIR-компоненты, а не для итоговой ставки CIR++. Отрицательные ставки после сдвига теоретически возможны, поэтому вывожу их долю отдельно и не обрезаю искусственно. Вариант Б при этом не гарантирует воспроизведения рыночной кривой OIS самими сценариями.
