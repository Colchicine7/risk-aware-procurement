# Risk-Aware Procurement Optimization for Food Supply Chains

How should a Delaware food manufacturer split a grain order among five regions? In this 2025 case study, the balanced plan lowers modeled delivered cost by **USD 4.29 per ton (2.03%)** and price risk by **3.22%** relative to 2024 sourcing shares.

[Executed notebook](procurement_optimization.ipynb) · [Data and sources](data/README.md) · [Static map](assets/sourcing_network.png)

![The Maryland route narrows as New Jersey gains share.](assets/sourcing_network.gif)

From minimum cost to balanced, **10.71 percentage points** shift from Rest of MD to the New Jersey part of Philadelphia. New Jersey prices fluctuate more on their own but move less closely with the cheapest mix. Band width shows order share.

## The procurement decision

The buyer is hypothetical. I use [Freight Analysis Framework](https://faf.ornl.gov/faf5/) truck shipments to Rest of Delaware for historical shares and 2012–2024 unit values as price proxies. Costs use **2024 USD per US ton (2,000 lb)**.

Choose each origin’s share $w_i$ up to its regional supply limit $u_i$. Forecast price $\hat p_i$ plus truck freight $f_i$ gives delivered cost per ton. Price risk is the standard deviation of the weighted sum of log prices, using a Ledoit–Wolf covariance estimate $\Sigma$.

$$
C(w)=\sum_i w_i(\hat p_i+f_i),\qquad R(w)=\sqrt{w^\top\Sigma w}.
$$

Subscripts $c$ and $r$ denote the minimum-cost and minimum-risk solutions. I scale each objective by the gap between these endpoints and solve

$$
\min_w\ (1-\lambda)\frac{C(w)-C_c}{C_r-C_c}
+\lambda\frac{R(w)-R_r}{R_c-R_r}
\quad\text{s.t.}\quad \sum_i w_i=1,\quad 0\le w_i\le u_i.
$$

I solve this convex program for 21 evenly spaced weights from 0 to 1 using SciPy (HiGHS and SLSQP). The balanced plan ($\lambda=0.35$) minimizes Euclidean distance to the normalized ideal $(0,0)$ on this grid. I check feasibility and optimality gaps for every solution.

## What changes for the buyer?

| Allocation | Purchase price | Freight | Delivered cost | Price risk |
|:--|--:|--:|--:|--:|
| Historical | 201.16 | 10.44 | 211.59 | 0.23855 |
| Minimum cost | 195.74 | 10.06 | 205.79 | 0.23581 |
| Minimum risk | 199.77 | 12.18 | 211.95 | 0.23013 |
| **Balanced** | **195.81** | **11.50** | **207.31** | **0.23086** |

Each row uses the same forecasts and rates. Totals use unrounded costs. Risk is dimensionless.

![Red dots mark orders changing origin.](assets/reallocation.gif)

At least **25.06% of the order** changes origin from historical to balanced. One dot represents about 0.1% of demand. [Static allocation](assets/reallocation.png)

**Verify capacity first.** The Philadelphia region’s Pennsylvania lane carried only 10.1 tons in 2024. The balanced plan assigns it 16.45% of demand. Capping it at its historical share and reoptimizing cuts savings to **USD 1.43 per ton**.

## What makes lower risk expensive?

[USDA](https://agtransport.usda.gov/Transportation-Costs/Quarterly-Grain-Truck-Rates/fxkn-2w9c) reports quarterly truck-mile rates at 25, 100 and 200 miles. I multiply each of the 12 national rates for 2024 by distance and divide by the [27.5-ton payload](https://www.ams.usda.gov/sites/default/files/media/GTOR4thQtr2024.pdf#page=6). A least-squares fit to these haul costs gives freight for $d_i$ [highway miles](https://ops.fhwa.dot.gov/freight/freight_analysis/faf/index.htm).

$$
f_i=3.437838+0.115916\,d_i \quad \text{USD per ton}.
$$

**Freight explains 95% of the premium** in the opening map. Buying a ton from New Jersey instead of Rest of MD adds USD 0.71 to its purchase price. The extra 116 miles add USD 13.43 in freight.

![Efficient frontier and regional shares as the buyer prioritizes risk.](assets/efficient_frontier.gif)

Across the whole order, **USD 1.51 per ton** above minimum cost closes 87% of the risk gap. The final 13% costs another **USD 4.65**. [Static frontier](assets/efficient_frontier.png)

## How forecasts guide sourcing

In 35 rolling predictions for 2018–2024, the last observed price gave a lower mean absolute error than exponential smoothing ($\alpha=0.5$), 46.43 versus 56.63 USD per ton. For the 2025 plan, I combine each region’s forecast price with its freight rate. This lets the buyer compare suppliers on delivered cost, then weigh those costs against the risk of relying on regions whose prices tend to rise together.

This retrospective test includes annual estimates and preliminary 2024 flows. Grain mix and shared estimation factors can affect measured co-movement. National rates may differ from local bids or overlap with freight in shipment values.

## Reproduce the analysis

Run from the repository root in a fresh Python 3.12 environment.

```bash
python -m pip install -r requirements.txt
python -m IPython procurement_optimization.ipynb
```

The terminal prints key results. Run all cells in Jupyter to inspect the tables. The figures show the reference run.

Adapted from collaborative doctoral research on food sourcing, portfolio risk and transportation networks.
