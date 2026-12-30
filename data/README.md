# Data dictionary

One destination (FAF 109, Rest of Delaware), one commodity (SCTG 02, cereal grains) and one domestic mode (truck). The CSVs are the complete inputs to the notebook. Monetary calculations use 2024 US dollars. A short ton weighs 2,000 lb.

## Prices

[prices.csv](prices.csv) has 65 records. Each `year` and `origin_id` pair identifies one `unit_price` in dollars per short ton for shipments to 109. All 65 underlying weights and values are positive. No gaps were filled.

| Years | BTS and FHWA regional data | Status | Value field |
|:--|:--|:--|:--|
| 2012 | [FAF4.5.1](https://www.bts.gov/faf/faf4/versions) | Base year | `value_2012` |
| 2013–2016 | FAF4.5.1 | Annual estimates | `curval_YYYY` |
| 2017 | [FAF5.7.1](https://faf.ornl.gov/faf5/) | Base year | `value_2017` |
| 2018–2023 | FAF5.7.1 | Annual estimates, including 2022 | `current_value_YYYY` |
| 2024 | [FAF5.7.1](https://www.bts.gov/faf/faf5) | Preliminary annual estimate | `current_value_2024` |

For each origin and year, I sum shipment values and tonnage over domestic records (trade type 1, mode 1). I divide millions of current dollars by thousands of short tons, multiply by 1,000 and multiply once by the ratio of the 2024 to annual [BEA GDP implicit price deflator, via FRED](https://fred.stlouisfed.org/series/A191RD3A086NBEA). The annual indices in order from 2012 to 2024 are 93.185, 94.771, 96.421, 97.316, 98.241, 100, 102.291, 103.979, 105.377, 110.186, 118.023, 122.390 and 125.428. Outside the benchmark years, the [fixed-base value fields](https://www.bts.gov/faf/faf4-faqs) would give a different price series.

The [2017 Commodity Flow Survey instructions](https://www2.census.gov/programs-surveys/cfs/technical-documentation/questionnaires/CFS-1100_17.pdf#page=5) call for net selling value at the plant, excluding freight. [FAF also estimates farm shipments](https://rosap.ntl.bts.gov/view/dot/68154) outside that survey. Adding freight assumes an origin price proxy. The aggregates cannot rule out overlap on particular movements. Changes in grain mix and the very small tonnage on lane 421 can affect comparisons.

## Sourcing and distance

[sourcing.csv](sourcing.csv) has one row per eligible region. `origin_id` and `destination_id` are FAF zone codes. `origin_name` follows the FAF5 lookup. Philadelphia and Washington refer to the indicated state portions of the metropolitan regions. [Census county membership](https://www2.census.gov/programs-surveys/cfs/technical-documentation/geographies/list2022.xlsx) agrees across the 2012 and 2017 definitions for all six zones.

The screen matches origin–destination pairs across both vintages, excludes within-zone shipments, and requires a highway path and at least five positive years per origin and five in common. All five retained origins have 13. Other origins appear in only one vintage. This conditions the benchmark on continuing lanes.

- `historical_flow_ktons` is the matched 2024 inbound flow in thousands of short tons. The regional screening extract retains four decimal places. `historical_share` divides this by the five-lane total of 2,284.3368 thousand short tons. The price panel uses the full-precision regional archives.
- `distance_miles` is the shortest path between representative highway nodes. I rebuilt the undirected [FAF5 highway graph](https://ops.fhwa.dot.gov/freight/freight_analysis/faf/index.htm) (V2021.05) with link lengths in miles. These modeled distances exclude local access to individual facilities. The map uses [BTS FAF5 regions](https://catalog.data.gov/dataset/freight-analysis-framework-faf5-regions) clipped to [Census 2023 cartographic state boundaries](https://www.census.gov/geographies/mapping-files/time-series/geo/cartographic-boundary.2023.html).
- `upper_bound` is the smaller of one and mean annual outbound supply divided by mean annual inbound demand. Both use the same matched interregional grain truck screen across destinations. The five supply means in ID order are 416.3471, 261.3134, 2,401.9125, 606.4647 and 222.1543 thousand short tons. Demand averages 1,350.7360. These ratios ignore competing buyers.

## Reading the figures

Band widths scale with order shares. The map smooths curves and offsets parallel bands to show where routes coincide. Moving marks indicate direction and relative volume. Distances use the original network. These paths are modeled routes between FAF zone nodes.

The smallest fraction that must change origin between two allocations is half the sum of the absolute share differences. The dot map rounds both allocations to 1,000 dots by largest remainders. The labels use full-precision shares. Moving dots represent reassigned orders, and *pp* denotes percentage points.

The frontier uses 4,001 weights to draw the curve. The highlighted balanced allocation comes from the 21 weights in the notebook. The 87% and 13% refer to the risk gap between the two efficient endpoints.

## Truck rates

[truck_rates.csv](truck_rates.csv) contains the [12 national USDA AMS quotes](https://agtransport.usda.gov/resource/fxkn-2w9c.csv?year=2024&region=National) for `year` 2024. Each `quarter` (1–4) has three `distance_miles` values (25, 100, 200). `rate_per_truck_mile` is USD per loaded truck-mile. The [USDA fourth-quarter advisory, p. 6](https://www.ams.usda.gov/sites/default/files/media/GTOR4thQtr2024.pdf#page=6) assumes 55,000 lb of grain. All five paths lie inside the calibration range. The fitted schedule is a national approximation.

The tables contain selected federal statistics and independently computed quantities. Map credits include FHWA, the U.S. Census Bureau, the Office of Management and Budget, and BTS as distributor. No agency endorsement is implied.
