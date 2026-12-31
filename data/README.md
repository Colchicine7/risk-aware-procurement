# Data dictionary

One destination (FAF 109, Rest of Delaware), one commodity (SCTG 02, cereal grains) and one domestic mode (truck). The CSVs are the complete inputs to the notebook. All prices and costs are in 2024 USD per ton. Throughout the repository, one ton means 2,000 lb (907.18474 kg), following the US convention used by FAF. The tonnage data retain their original units.

## Prices

[prices.csv](prices.csv) has 65 records. Each `year` and `origin_id` pair identifies one `unit_price` in dollars per ton for shipments to 109. All 65 underlying weights and values are positive. No gaps were filled.

| Years | BTS and FHWA regional data | Status | Value field |
|:--|:--|:--|:--|
| 2012 | [FAF4.5.1](https://www.bts.gov/faf/faf4/versions) | Base year | `value_2012` |
| 2013–2016 | FAF4.5.1 | Annual estimates | `curval_YYYY` |
| 2017 | [FAF5.7.1](https://faf.ornl.gov/faf5/) | Base year | `value_2017` |
| 2018–2023 | FAF5.7.1 | Annual estimates, including 2022 | `current_value_YYYY` |
| 2024 | [FAF5.7.1](https://www.bts.gov/faf/faf5) | Preliminary annual estimate | `current_value_2024` |

For each origin and year, I sum shipment values and tonnage over domestic records (trade type 1, mode 1). I divide millions of current dollars by thousands of tons, multiply by 1,000 and multiply once by the ratio of the 2024 to annual [BEA GDP implicit price deflator, via FRED](https://fred.stlouisfed.org/series/A191RD3A086NBEA). The annual indices in order from 2012 to 2024 are 93.185, 94.771, 96.421, 97.316, 98.241, 100, 102.291, 103.979, 105.377, 110.186, 118.023, 122.390 and 125.428. Outside the benchmark years, the [fixed-base value fields](https://www.bts.gov/faf/faf4-faqs) would give a different price series.

The [2017 Commodity Flow Survey instructions](https://www2.census.gov/programs-surveys/cfs/technical-documentation/questionnaires/CFS-1100_17.pdf#page=5) call for net selling value at the plant, excluding freight. [FAF also estimates farm shipments](https://rosap.ntl.bts.gov/view/dot/68154) outside that survey. Adding freight assumes an origin price proxy. The aggregates cannot rule out overlap on particular movements. Grain mix can change from year to year. The Pennsylvania part of the Philadelphia region shipped just 10.1 tons on this lane in 2024, so its unit value may reflect very few shipments.

## Sourcing and distance

[sourcing.csv](sourcing.csv) has one row per eligible region. `origin_id` and `destination_id` are FAF zone codes. `origin_name` follows the FAF5 lookup. Philadelphia and Washington refer to the indicated state portions of the metropolitan regions. [Census county membership](https://www2.census.gov/programs-surveys/cfs/technical-documentation/geographies/list2022.xlsx) agrees across the 2012 and 2017 definitions for all six zones.

The screen matches origin–destination pairs across both vintages, excludes within-zone shipments, and requires a highway path and at least five positive years per origin and five in common. All five retained origins have 13. Other origins appear in only one vintage. This conditions the benchmark on continuing lanes.

- `historical_flow_ktons` is the matched 2024 inbound flow in thousands of tons. The regional screening extract retains four decimal places. `historical_share` divides this by the five-lane total of 2,284.3368 thousand tons. The price panel uses the full-precision regional archives.
- `distance_miles` is the shortest path between representative highway nodes. I rebuilt the undirected [FAF5 highway graph](https://ops.fhwa.dot.gov/freight/freight_analysis/faf/index.htm) (V2021.05) with link lengths in miles. These modeled distances exclude local access to individual facilities. The map uses [BTS FAF5 regions](https://catalog.data.gov/dataset/freight-analysis-framework-faf5-regions) clipped to [Census 2023 cartographic state boundaries](https://www.census.gov/geographies/mapping-files/time-series/geo/cartographic-boundary.2023.html).
- `upper_bound` is the smaller of one and mean annual outbound supply divided by mean annual inbound demand. Both use the same matched interregional grain truck screen across destinations. Across 2012–2024 the supply means in CSV row order are 416.3471, 261.3134, 2,401.9125, 606.4647 and 222.1543 thousand tons. Demand averages 1,350.7360 thousand tons. These ratios ignore competing buyers. In the capacity check only, the Pennsylvania share cannot exceed its 2024 share, computed as 0.0101 / 2,284.3368 before rounding.

## Reading the figures

Band widths scale with order shares. The map smooths curves and offsets parallel bands to show where routes coincide. Moving marks indicate direction and relative volume. Distances use the original network. These paths are modeled routes between FAF zone nodes.

The smallest fraction that must change origin between two allocations is half the sum of the absolute share differences. The dot map rounds both allocations to 1,000 dots by largest remainders. The labels use full-precision shares. Moving dots represent the reassigned share. For example, +16.45% means that the region gains 16.45% of the entire order.

The frontier uses 4,001 risk weights to draw the curve. The highlighted balanced allocation comes from the 21 weights in the notebook. The 87% and 13% refer to the risk gap between the two efficient endpoints.

## Truck rates

[truck_rates.csv](truck_rates.csv) reproduces the 12 national observations from [USDA AMS Quarterly Grain Truck Rates](https://agtransport.usda.gov/Transportation-Costs/Quarterly-Grain-Truck-Rates/fxkn-2w9c) for [2024, region National](https://agtransport.usda.gov/resource/fxkn-2w9c.csv?year=2024&region=National). Each quarter reports a rate per mile per truckload at three reference distances. `distance_miles` is the numeric part of `distance`. `rate_per_truck_mile` is USDA's `rate_mile_trukload` in dollars.

The [USDA advisory, pp. 3 and 6](https://www.ams.usda.gov/sites/default/files/media/GTOR4thQtr2024.pdf#page=6) assumes 55,000 lb of grain per truck. Dividing by 2,000 gives a 27.5-ton payload. The gross vehicle weight includes the truck and is inappropriate for this conversion.

1. Convert each reported rate to dollars per ton for the entire haul. In 2024 Q4, the 100-mile rate was USD 4.27 per truck-mile. One truckload costs USD 427, or USD 15.53 per ton.
2. Regress the 12 haul costs on an intercept and reference miles by ordinary least squares, giving each quarter and distance equal weight. The fitted cost at 100 miles is USD 15.03 per ton. It pools all observations.
3. Evaluate the fitted line at each unrounded highway distance. For Rest of MD, 44.1537 miles gives USD 8.56 per ton. Add that amount once to the forecast purchase price. The fitted cost already covers the entire trip.

All five routes lie within 25–200 miles. The fit describes national rates at three distances. It cannot establish the accuracy of local bids. Freight is held fixed for the illustrative 2025 decision.

The tables contain selected federal statistics and independently computed quantities. Map credits include FHWA, the U.S. Census Bureau, the Office of Management and Budget, and BTS as distributor. No agency endorsement is implied.
