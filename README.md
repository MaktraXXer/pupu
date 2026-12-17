X_B = X_A.copy()

df_ois = ois_df(t)

KS_B = show_cb_forecast(
    X_B,
    df_ois,
    'MONTE-CARLO CIR++ — прогноз ЦБ, вариант Б',
    'Monte_Carlo_CB_B.xlsx'
)
