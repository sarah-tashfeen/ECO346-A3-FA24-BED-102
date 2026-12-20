# ECO346-A3-FA24-BED-102

Focus country: Kyrgyz Republic (KGZ). 2023 remittances: 18.86% of GDP. Change 2013 to 2023: -12.20 percentage points.

## Question 1
ISO_A3 shows -99 for Norway and France, which is a known issue for countries with overseas territories, so they don't match. ISO_A3_EH provides the correct codes for them. Many units still have missing values because some countries don't have 2023 World Bank data (Somalia, Cuba, Afghanistan), some aren't considered World Bank economies (Taiwan, Greenland), and 31 small economies, including Malta and the Maldives, don't appear on this coarse map.
- Economies after removing aggregates: 217
- Economies with a 2023 value: 174
- Map units receiving a value: ISO_A3 = 141, ISO_A3_EH = 143, ADM0_A3 = 142 (best key: ISO_A3_EH)
- Unit recovered by recoding: Kosovo (-99 in ISO_A3_EH, XKX at the World Bank)
- Final map units with a value: 144
- Focus country: Kyrgyz Republic, 2023 value 18.86% of GDP, and it has a map unit.
- Map: figures/fig1_map.svg (Equal Earth, EPSG:8857, Antarctica excluded, grey = no data)

## Question 2
A choropleth should use Equal Earth because it keeps areas accurate. Choropleths use area to communicate data, so the projection needs to preserve the actual size of countries. Web Mercator makes land farther from the equator look bigger. In my table, Europe covers 31.1% of the map compared to Africa's 10.2%, but in Equal Earth, Africa covers 22.2% while Europe covers 17.1%. Mercator makes Europe appear three times larger than Africa, even though Africa is actually bigger. This gives high-latitude countries more visual importance than they should have.
Figure: figures/fig2_projections.svg (Web Mercator beside Equal Earth)
| Continent | Web Mercator % | Equal Earth % |
|---|---|---|
| Africa | 10.2 | 22.2 |
| Asia | 14.4 | 23.1 |
| Europe | 31.1 | 17.1 |
| North America | 34.6 | 18.1 |
| Oceania | 3.3 | 6.3 |
| South America | 6.4 | 13.2 |

## Question 3
Zero represents no change, so it is the natural midpoint between increases and decreases. One colour should represent increases and the other decreases. If both sides of the scale have different lengths, the same colour intensity will represent different amounts of change on each side, and the neutral colour will no longer represent zero. As a result, an increase of 5 points might look stronger than a decrease of 5 points, which can mislead readers when comparing gains and losses.
- Countries on the map with a change: 141
- Countries showing a fall: 57
- Largest rise: Nicaragua, +16.34 percentage points
- Largest fall: Armenia, -13.32 percentage points
- Kyrgyz Republic: 31.06% in 2013, 18.86% in 2023, change -12.20 percentage points
- Map: figures/fig3_change.svg (diverging palette, midpoint zero, scale -17 to +17)
