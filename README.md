a, theta, sigma = P_HIST

P_VOL2 = (a, theta, 2*sigma)

print(f'Исходная sigma: {sigma:.6f}')
print(f'Новая sigma: {2*sigma:.6f}')
print(f'Коэффициент Феллера: {2*a*theta/(2*sigma)**2:.4f}')
print(f'Условие Феллера: {2*a*theta > (2*sigma)**2}')

X_VOL2, mc_info_vol2 = MC_simulations(
    FORECAST_MONTHS,
    FORECAST_N_SIM,
    *P_VOL2,
    seed=FORECAST_SEED,
    diagnostics=True
)

stats_vol2 = plot_forecast(
    X_VOL2, P_VOL2,
    'MONTE-CARLO CIR++ — удвоенная волатильность'
)

print(mc_info_vol2)

pd.DataFrame(X_VOL2).to_excel('Monte_Carlo_Volatility_x2.xlsx')
