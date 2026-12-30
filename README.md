# Risk-Aware Procurement Optimization for Food Supply Chains

*Balancing delivered costs and price uncertainty in agricultural supply chains.*

How should a Delaware food manufacturer split a grain order among five regions? Compared with historical sourcing, a balanced mix lowers expected delivered cost by **USD 4.29 per short ton (2.03%)** and price risk by **3.22%**.

[Read the executed notebook](procurement_optimization.ipynb) · [Inspect the data](data/README.md) · [View the static map](assets/sourcing_network.png)

![The 44-mile Maryland route narrows as the 160-mile New Jersey route gains share.](assets/sourcing_network.gif)

The map starts with the cheapest mix. As the buyer gives price stability more weight, **10.71 percentage points shift from Rest of MD to the New Jersey part of the Philadelphia region**. Band width represents the share of the order. Colors run side by side where modeled highway paths converge.

## What changes for the buyer?

I model a hypothetical buyer in Rest of Delaware. The benchmark uses 2024 cereal grain shipments by truck from five eligible Freight Analysis Framework (FAF) zones. I hold demand, price forecasts and freight rates fixed across all four allocations.

| Allocation | Procurement | Freight | Delivered cost | Price risk |
|:--|--:|--:|--:|--:|
| Historical | 201.16 | 10.44 | 211.59 | 0.23855 |
| Minimum cost | 195.74 | 10.06 | 205.79 | 0.23581 |
| Minimum risk | 199.77 | 12.18 | 211.95 | 0.23013 |
| **Balanced** | **195.81** | **11.50** | **207.31** | **0.23086** |

Costs are in 2024 USD per short ton. Price risk is the standard deviation of a weighted sum of log prices. Totals and changes use unrounded values.

![Red dots mark the 25.06% of the grain order that changes origin.](assets/reallocation.gif)

Moving from the historical pattern to the balanced mix requires changing the origin of at least **25.06% of the order**. The largest share falls from 64.25% to 42.02%. Each dot represents about 0.1% of demand. [View the static allocation](assets/reallocation.png)

**Check capacity before contracting.** The Delaware and Pennsylvania parts of the Philadelphia region both reach their modeled limits. The Pennsylvania lane carried only about ten short tons in the benchmark year. Verify available volumes, grain specifications and delivered quotes before assigning it 16.45% of the order.

## How much is lower risk worth?

![The frontier flattens as sourcing expands from three regions to five.](assets/efficient_frontier.gif)

Starting from minimum cost, an extra **USD 1.51 per short ton** buys 87% of the risk reduction available between the two endpoints. The remaining 13% costs another **USD 4.65**. The open circle marks the historical benchmark. [View the static frontier](assets/efficient_frontier.png)

## Method and data

I forecast shipment unit values from [FAF4](https://www.bts.gov/faf/faf4) and [FAF5](https://faf.ornl.gov/faf5/) using simple exponential smoothing. In rolling tests, the last observed price had lower mean absolute error (46.43 versus 56.63). I retain the prespecified smoother for the decision exercise.

I fit [USDA grain truck rates](https://agtransport.usda.gov/Transportation-Costs/Quarterly-Grain-Truck-Rates/fxkn-2w9c) to distance and apply the estimates to [FAF highway network](https://ops.fhwa.dot.gov/freight/freight_analysis/faf/index.htm) paths. Ledoit–Wolf shrinkage stabilizes the covariance estimate. I solve 21 weighted cost–risk problems and select the allocation closest to the normalized ideal.

## Reproduce the analysis

Install the dependencies from the repository root in a fresh Python 3.12 environment.

```bash
python -m pip install -r requirements.txt
```

Open `procurement_optimization.ipynb` in Jupyter or VS Code, select the environment as the kernel and run all cells in order. The notebook recalculates the results from three local CSV files. The pre-rendered figures show the reference run and stay fixed when inputs change.

## Limitations

This retrospective exercise uses 2012–2024 data, including annual estimates and preliminary 2024 flows. Differences in grain mix, common estimation factors and a change in FAF vintage can affect measured co-movement. Regional supply limits cannot establish firm-level capacity. National freight estimates may differ from quotes or overlap with charges embedded in shipment values.

## Research background

I adapted this case from collaborative doctoral research on food sourcing, portfolio risk and transportation networks.
