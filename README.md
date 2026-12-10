# Hi, I'm Claudio Arias

Economics student from Buenos Aires, Argentina, learning to build software around economic data.
Projects are built with AI assistance. Each README states its sources, its limits and
what the results do not show.

## Projects and results

One line per project: the question, the main result in short, and the date of its last update.
Details and caveats are in each project's README.

### Forecasting and econometrics

| Project | Question | Main result | Updated |
|---|---|---|---|
| [rem-scorecard](https://github.com/claudioarg/rem-scorecard) | How accurate are market forecasts of inflation and the exchange rate (BCRA REM)? | Beat a naive forecast at every horizon, but under-predict inflation 3 to 6 months ahead by 0.56 to 0.95 pp a month. | 10&nbsp;Dec&nbsp;2026 |
| [ipc-jerarquico](https://github.com/claudioarg/ipc-jerarquico) | Does forecasting the CPI from its 72 region-by-division parts improve the headline forecast? | No. Reconciled forecasts are equal or slightly worse than a direct model on the headline. | 9&nbsp;Dec&nbsp;2026 |
| [passthrough](https://github.com/claudioarg/passthrough) | How much do consumer prices move after the exchange rate moves? | About 0.17 pp on impact and 0.6 pp after six months per 1% depreciation; the 12-month response is not pinned down. | 9&nbsp;Dec&nbsp;2026 |
| [emae-nowcast](https://github.com/claudioarg/emae-nowcast) | Can earlier indicators nowcast economic activity (EMAE) before INDEC publishes it? | Weak result: the bridge model does not reliably beat an AR benchmark; the gain is concentrated in 2021. | 9&nbsp;Dec&nbsp;2026 |
| [vacamuerta-empleo](https://github.com/claudioarg/vacamuerta-empleo) | Did the Vaca Muerta boom raise non-oil private employment? | Not identified: about +4%, but no randomization p-value is below 0.11. | 9&nbsp;Dec&nbsp;2026 |

### Finance

| Project | Question | Main result | Updated |
|---|---|---|---|
| [curvas-bonos](https://github.com/claudioarg/curvas-bonos) | Yield, duration and curve fit of Argentine USD sovereign bonds | Local-law bonds yield 74 to 228 bp more than the New York law curve for the same cash flows. | 9&nbsp;Dec&nbsp;2026 |
| [riesgo-default](https://github.com/claudioarg/riesgo-default) | What default probability do bond prices imply? | The recovery assumption dominates: moving it from 0% to 40% roughly doubles the implied hazard. | 9&nbsp;Dec&nbsp;2026 |
| [irrbb-lab](https://github.com/claudioarg/irrbb-lab) | Basel interest-rate shocks on an illustrative bank (EVE and NII) | The deposit assumptions decide the answer: a parallel rate rise costs 11% to 54% of Tier 1. | 9&nbsp;Dec&nbsp;2026 |
| [reservas-bcra](https://github.com/claudioarg/reservas-bcra) | Where did BCRA reserves come from and go, 2003-2026? | Up USD 38.3 billion in total; market purchases added USD 94.6 billion, mostly offset by other sources. | 10&nbsp;Dec&nbsp;2026 |
| [balance-bench](https://github.com/claudioarg/balance-bench) | How well do simple rules read figures from annual reports? | 34% recall on the tuning filings, 5% on held-out ones: rules do not carry over to new layouts. | 10&nbsp;Dec&nbsp;2026 |
| [cuanto-para-dolarizar](https://github.com/claudioarg/cuanto-para-dolarizar) | How many dollars would Argentina need to dollarize today? | Gross reserves cover the monetary base (USD 30,072 m), but currency plus private peso deposits needs USD 99,051 m, 2.0 times gross reserves. | 10&nbsp;Dec&nbsp;2026 |
| [reservas-meta](https://github.com/claudioarg/reservas-meta) | How many dollars a day must the BCRA buy to hit the IMF net reserves target by 31 Dec 2026? | To close a USD 1,427 m gap in 18 business days it must buy USD 79 m a day, 2.6 times its November pace, or USD 132 m a day if recent outflows continue. | 10&nbsp;Dec&nbsp;2026 |

### Markets and game theory

| Project | Question | Main result | Updated |
|---|---|---|---|
| [colusion-algoritmica](https://github.com/claudioarg/colusion-algoritmica) | Do Q-learning pricing agents learn to collude? (Calvano et al. 2020) | Yes: mean profit gain 0.849, as in the paper; a price cut is unprofitable in 93.6% of cases. | 9&nbsp;Dec&nbsp;2026 |
| [subasta-lab](https://github.com/claudioarg/subasta-lab) | A double-auction market you play in the browser against bots | Teaching tool: switch on a price ceiling or a tax and watch market efficiency fall. | 9&nbsp;Dec&nbsp;2026 |

### Public policy and data

| Project | Question | Main result | Updated |
|---|---|---|---|
| [ajuste-fiscal-ar](https://github.com/claudioarg/ajuste-fiscal-ar) | What explains the change in Argentina's fiscal result, in real terms? | A spending cut: real primary spending fell 27.5% from 2023 to 2024, revenue 5.6%. | 9&nbsp;Dec&nbsp;2026 |
| [pobreza-eph](https://github.com/claudioarg/pobreza-eph) | Poverty from EPH microdata, and growth vs redistribution | Replicates INDEC within 0.11 pp on average; poverty fell from 52.9% (2024S1) to 32.2% (2026S1). | 9&nbsp;Dec&nbsp;2026 |
| [compras-abiertas](https://github.com/claudioarg/compras-abiertas) | Low-competition red flags in public procurement | Awards without competition fell from 10.8% to 5.4% of procedures (2019 to 2025), but not in pesos. | 9&nbsp;Dec&nbsp;2026 |
| [vintages-ar](https://github.com/claudioarg/vintages-ar) | Which official figure was known on each date? | Capturing versions since 2026-12-09; no revisions recorded yet. | 9&nbsp;Dec&nbsp;2026 |
| [whatif-moratoria-previsional](https://github.com/claudioarg/whatif-moratoria-previsional) | What if the pension moratoria had not existed? (scenario, not a forecast) | Coverage of people aged 60 to 90 would fall from 84.6% to 35.6%-77.5%; net saving 1.18% to 2.28% of GDP. | 10&nbsp;Dec&nbsp;2026 |
| [deuda-sostenible](https://github.com/claudioarg/deuda-sostenible) | What primary surplus keeps Argentina's debt stable or brings it down to 50% of GDP by 2031? | Reaching 50% from 69.4% of GDP needs a primary surplus of 3.66% of GDP a year, against a recurring 0.90% today (1.86% to 7.80% across scenarios). | 10&nbsp;Dec&nbsp;2026 |
| [alquiler-accesible](https://github.com/claudioarg/alquiler-accesible) | What household income does it take to rent a typical Buenos Aires City apartment within the 30% rule? | A 2-room apartment needs ARS 2,666,980 a month; 45.9% of renter households reach it, and only 20.7% of workers on one salary. | 10&nbsp;Dec&nbsp;2026 |

## Tools

Python · pandas · statsmodels · FastAPI · Git

## Contact

claudioariascad@gmail.com
