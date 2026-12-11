# Part A - AI Use-Case Brief

**Use case: Early warning for drought-driven pasture shortage in Kenya's pastoralist areas**

## 1. The problem
- Pastoralist communities in Kenya's arid and semi-arid lands (ASALs) depend on rain-fed pasture and water for their livestock.
- When rains fail, pasture and water dry up before anyone reacts. Animals weaken and die, herders travel long distances to find grazing, and conflict over scarce resources rises.
- It affects herding families, local markets (livestock prices crash), county governments and relief agencies, who often respond only after losses have already happened.

## 2. The prediction
- The AI would predict **how severe the pasture shortage will be in a given ward in the next 4-8 weeks**, for example as a vegetation-health score or a risk level (low, moderate, severe).
- The output would be sent as simple alerts (SMS or a county dashboard) so herders and officials can act early: move animals, destock, or pre-position water and feed.

## 3. The data
- **Satellite data:** vegetation greenness (NDVI), land surface temperature and soil moisture, from sources such as NASA MODIS or Sentinel.
- **Rainfall data:** satellite estimates (e.g. CHIRPS) plus records from the Kenya Meteorological Department.
- **Ground data:** livestock body-condition and pasture reports from the National Drought Management Authority (NDMA) monthly surveys, and livestock market prices.
- **Local reports:** water point status and herd movement reports from community scouts and county officers.
- Past data (10+ years) is used for training, with new data added every week or month.

## 4. The paradigm
- **Supervised learning**, mainly **classification** (predict risk level: low / moderate / severe), with **regression** as an option (predict the exact vegetation score).
- Why: we have historical examples where the inputs (rain, greenness, temperature) are known and the outcome (how bad the shortage became, from NDMA records) is also known, so the model can learn that link and apply it to new data.
- Unsupervised learning could help on the side (grouping similar wards), but it cannot predict a known outcome, and reinforcement learning does not fit because there is no environment to learn through trial and error.

## 5. The risks
- **Unfair coverage:** remote wards with few weather stations, patchy phone networks or little survey data would get less accurate predictions, so the communities most at risk could be the ones the system serves worst.
- **Wrong alerts:** a false alarm can cause unnecessary destocking at a loss, while a missed alert can cost lives and livestock. Predictions should support human officers and community knowledge, not replace them.
