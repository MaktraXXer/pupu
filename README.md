def mc_price_report(paths, discount):
    rates = paths[1:] + KS_MINUS_RUONIA
    months = np.rint(np.array(REPORT_MATURITIES)*12).astype(int)

    def mc_option_matrix(strikes, option_type):
        rows = []

        for k in strikes:
            if option_type == 'cap':
                payoff = np.maximum(rates - k, 0)
            else:
                payoff = np.maximum(k - rates, 0)

            pv = np.cumsum(payoff * discount * DT, axis=0)
            rows.append(pv[months-1].mean(axis=1)*100)

        return pd.DataFrame(
            rows,
            index=[f'{k*100:.1f}%' for k in strikes],
            columns=[f'{t:g}Y' for t in REPORT_MATURITIES]
        )

    irs = {}
    for tenor, m in IRS_TENORS_MONTHS.items():
        irs[tenor] = (
            (rates[:m]*discount[:m]).mean(axis=1).sum()
            / discount[:m].mean(axis=1).sum()
        )

    return dict(
        cap_raw=mc_option_matrix(REPORT_CAP_STRIKES, 'cap'),
        floor_raw=mc_option_matrix(REPORT_FLOOR_STRIKES, 'floor'),
        irs=pd.DataFrame.from_dict(
            irs, orient='index', columns=['model_mid']
        )
    )

t = np.arange(1, len(X))*DT
discount_ois = ois_df(t)[:, None]

prices_mc_ois = mc_price_report(X, discount_ois)
show_prices(prices_mc_ois)



discount_mc = np.exp(-np.cumsum(X[:-1]*DT, axis=0))

prices_mc_short = mc_price_report(X, discount_mc)
show_prices(prices_mc_short)
