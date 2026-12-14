# Carbon-price risk: Value at Risk for carbon allowances vs Brent oil

A Python risk analysis measuring how much a USD 1 million position in carbon allowances could lose in a bad day, compared with the same position in Brent crude oil. It uses three Value at Risk (VaR) methods, Expected Shortfall and a backtest.

## Question
How risky is carbon compared with oil, and do different VaR methods give the same answer?

## Data
- **Carbon:** `KRBN`, KraneShares Global Carbon Strategy ETF (futures on EU ETS, California and RGGI allowances), from [yfinance](https://pypi.org/project/yfinance/)
- **Oil:** Brent crude spot price, FRED series [DCOILBRENTEU](https://fred.stlouisfed.org/series/DCOILBRENTEU) (U.S. Energy Information Administration)
- Period: December 2021 to December 2026, daily data

## Methods
- Daily log returns and volatility
- 95% and 99% one-day VaR by **historical simulation**, **parametric (normal)** method and **Monte Carlo** simulation (100,000 draws)
- **Expected Shortfall** (average loss on days worse than VaR)
- 10-day VaR using the square-root-of-time rule (Basel convention)
- **Backtest:** rolling 250-day historical VaR, counting how often actual losses exceeded it, checked with the Kupiec test

## Results

**One-day VaR and Expected Shortfall (% of position)**

| Asset | Confidence | Historical VaR | Parametric VaR | Monte Carlo VaR | Expected Shortfall |
|---|---|---|---|---|---|
| Carbon (KRBN) | 95% | 2.50% | 2.77% | 2.77% | 4.06% |
| Carbon (KRBN) | 99% | 4.69% | 3.92% | 3.93% | 6.93% |
| Brent oil | 95% | 4.44% | 4.54% | 4.53% | 6.64% |
| Brent oil | 99% | 7.23% | 6.44% | 6.41% | 10.90% |

**VaR on a USD 1 million position (historical method)**

| Asset | 95% 1-day | 99% 1-day | 95% 10-day | 99% 10-day |
|---|---|---|---|---|
| Carbon (KRBN) | $24,975 | $46,886 | $78,978 | $148,268 |
| Brent oil | $44,402 | $72,296 | $140,412 | $228,619 |

**Backtest of 95% VaR**

| Asset | Days tested | Breaches | Breach rate | Expected | Kupiec test |
|---|---|---|---|---|---|
| Carbon (KRBN) | 1,004 | 45 | 4.5% | 5% | Passed |
| Brent oil | 1,010 | 59 | 5.8% | 5% | Passed |

![Daily returns and VaR](var_histograms.png)

![Rolling volatility](rolling_volatility.png)

## Key findings
1. **Oil was riskier than carbon.** Brent's one-day 95% VaR (4.44%) was about 1.8 times carbon's (2.50%), and its 99% VaR was about 1.5 times higher (7.23% vs 4.69%).
2. **In money terms:** on a USD 1 million position, a 1-in-100 bad day would cost about $72,000 in oil but about $47,000 in carbon. Over 10 days, the 99% VaR rises to about $229,000 for oil and $148,000 for carbon.
3. **Extreme losses are larger than the normal distribution predicts.** At 95%, all three methods give similar results. At 99%, historical VaR is higher than the parametric and Monte Carlo results: about 20% higher for carbon and 12% higher for oil. Returns have fat tails, so normal-based models underestimate the worst days, and Expected Shortfall (6.9% for carbon and 10.9% for oil at 99%) shows how severe those days are.
4. **The historical model held up in the backtest.** Carbon breached its 95% VaR on 4.5% of days and oil on 5.8%, both close to the expected 5% and accepted by the Kupiec test. The breaches cluster in high-volatility periods, especially the 2022 energy crisis, as the rolling-volatility chart shows.
5. **Why it matters for climate finance:** carbon prices set the compliance cost for emitters and the revenue for green projects. Their swings are a direct transition risk that banks need to include in credit models and climate stress tests. Carbon prices move on policy decisions, energy-market shocks and the economic cycle, so a risk manager should use fat-tail methods such as historical VaR and Expected Shortfall rather than relying only on the normal distribution.

## Limitations
KRBN is a diversified basket of carbon markets, so it is less volatile than the EU allowance price alone. The square-root-of-time rule assumes independent daily returns. Five years of data include the unusual 2022 energy crisis, and past volatility does not predict future losses.

## How to run
Open `carbon_price_var.ipynb` in [Google Colab](https://colab.research.google.com/) and choose **Runtime → Run all**.

## Author
Ayesha Noor, BBA (Banking & Finance), University of the Punjab
