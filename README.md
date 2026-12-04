# Does LSTM skill depend on basin response time?

### A first look with 20 CAMELS-US basins and NeuralHydrology

One LSTM was trained on 20 US basins that range from very slow to very flashy, to see whether its daily streamflow skill (NSE) changes with how fast a basin responds. This is a small first step towards a bigger question: in operational flood forecasting, how long human forecasters keep their advantage over ML models may depend on basin response time. This project does **not** test forecasting. It only checks whether plain daily simulation skill is related to response speed.

## Question

When one LSTM is trained on many basins, is its test-period NSE related to basin flashiness, area or slope?

## Data

- **CAMELS-US** (Newman et al. 2015; Addor et al. 2017), version 1.2, from the official Zenodo record: Daymet daily weather, USGS daily streamflow and catchment attributes.
- The time-series zip has two top folders (an empty skeleton and the real data), so the notebook moves the real weather and streamflow folders into one folder before training.
- 674 streamflow records were read. 655 basins had at least 95% complete streamflow over 1980 to 2008 and also had weather and attribute files.

## Method

1. **Flashiness:** Richards-Baker index for each basin, RB = sum of |day-to-day change in flow| / sum of flow, over 1980 to 2008. Low RB means smooth, slow flow; high RB means flow that jumps up and down quickly.
2. **Basin choice:** the 655 eligible basins were sorted by RB, and 20 evenly spaced in rank were selected (RB 0.009 to 1.566; area 6 to 1,782 km²; mean slope 2.2 to 159.4 m/km).
3. **Model:** one LSTM (NeuralHydrology `cudalstm`, 64 hidden units, 365-day input sequence, dropout 0.4, NSE loss, 30 epochs, seed 42) trained on all 20 basins together. Inputs: five Daymet variables (precipitation, radiation, maximum and minimum temperature, vapour pressure) and ten static attributes (elevation, slope, area, forest fraction, mean precipitation, mean PET, aridity, snow fraction, high and low precipitation frequency). RB is not an input.
4. **Periods** (standard CAMELS split): train Oct 1999 to Sep 2008, validation Oct 1980 to Sep 1989, test Oct 1989 to Sep 1999. All results below are from the unseen test period.
5. **Analysis:** Spearman rank correlation between test NSE and RB, area, slope and baseflow index.

Training took about 4 minutes on a free Colab T4 GPU.

## Key figure

![NSE vs basin characteristics](figures/fig1_nse_vs_basin_characteristics.png)

Example hydrographs for the slowest and flashiest basins: [fig2](figures/fig2_hydrographs_slowest_vs_flashiest.png).

## Findings

**Overall skill:** median test NSE 0.63, mean 0.52, range -1.43 to 0.87. The best basin was the Little Tennessee River, NC (0.865); the weakest apart from one outlier was Beaver Creek, TX (0.303). These scores are lower than published CAMELS LSTM benchmarks, which train on hundreds of basins and average several runs.

**Skill vs basin properties (all 20 basins):**

| Property | Spearman rho | p-value |
|---|---|---|
| Flashiness (RB) | -0.36 | 0.120 |
| Area | +0.35 | 0.128 |
| Mean slope | -0.03 | 0.890 |
| Baseflow index | +0.19 | 0.420 |

NSE tended to be lower in flashier and smaller basins, but no relationship was statistically significant. Slope showed no relationship.

**The slowest basin is a special case.** Rhoads Fork, SD (RB 0.009, baseflow index 0.98) is spring-fed with nearly constant flow. Its NSE was -1.43. The hydrograph shows the model overestimates flow all year and reacts to rain events that the real stream does not show. NSE also penalises this basin heavily, because its observed flow barely varies. As a sensitivity check, excluding it gives rho = -0.59, p = 0.008 for flashiness vs NSE (19 basins). **This exclusion was decided after seeing the results, and several tests were run, so I treat it as a hypothesis to test on more basins, not as a finding.**

**Flashiness and dryness go together in this sample.** The four flashiest basins are in Texas or North Carolina, and the flashiest, Seco Creek, TX (RB 1.566, baseflow index 0.007), was dry for the whole 1995-96 water year shown in Figure 2. The model still predicted small flows and spikes there. So lower skill in flashy basins may partly reflect intermittent, dry-climate flow rather than response speed alone.

**"Slow" here does not mean large.** The slowest basins are small groundwater-fed or snow-dominated basins (e.g. Rhoads Fork 21 km²; Logan House Creek, NV 6 km²). CAMELS basins are mostly small to medium (here 6 to 1,782 km²), so this tests response speed across flow regimes, not across basin sizes.

### All 20 basins (slowest first)

| Basin | Name | RB | Area (km²) | Slope (m/km) | NSE |
|---|---|---|---|---|---|
| 06408700 | Rhoads Fork near Rochford, SD | 0.009 | 20.8 | 35.4 | -1.426 |
| 09210500 | Fontenelle Creek near Herschler Ranch, WY | 0.076 | 398.3 | 59.5 | 0.791 |
| 10336740 | Logan House Creek near Glenbrook, NV | 0.098 | 5.5 | 81.5 | 0.635 |
| 06622700 | North Brush Creek near Saratoga, WY | 0.124 | 98.7 | 71.3 | 0.760 |
| 02231000 | St. Marys River near Macclenny, FL | 0.164 | 1748.4 | 2.2 | 0.790 |
| 03500000 | Little Tennessee River near Prentiss, NC | 0.199 | 361.1 | 67.9 | 0.865 |
| 02361000 | Choctawhatchee River near Newton, AL | 0.239 | 1781.6 | 8.3 | 0.648 |
| 05444000 | Elkhorn Creek near Penrose, IL | 0.266 | 376.4 | 6.3 | 0.460 |
| 02479300 | Red Creek at Vestry, MS | 0.286 | 1144.2 | 5.9 | 0.725 |
| 01510000 | Otselic River at Cincinnatus, NY | 0.313 | 383.0 | 28.8 | 0.650 |
| 04233000 | Cayuga Inlet near Ithaca, NY | 0.333 | 91.9 | 40.1 | 0.532 |
| 06876700 | Salt Creek near Ada, KS | 0.354 | 1056.4 | 8.4 | 0.613 |
| 08158700 | Onion Creek near Driftwood, TX | 0.381 | 320.3 | 13.4 | 0.654 |
| 01518862 | Cowanesque River at Westfield, PA | 0.414 | 233.9 | 37.3 | 0.542 |
| 12147600 | South Fork Tolt River near Index, WA | 0.465 | 14.1 | 159.4 | 0.438 |
| 02464000 | North River near Samantha, AL | 0.530 | 578.9 | 9.7 | 0.825 |
| 07299670 | Groesbeck Creek at SH 6 near Quanah, TX | 0.631 | 828.4 | 6.8 | 0.625 |
| 02128000 | Little River near Star, NC | 0.713 | 273.5 | 9.0 | 0.501 |
| 08150800 | Beaver Creek near Mason, TX | 0.868 | 557.5 | 14.6 | 0.303 |
| 08202700 | Seco Creek at Rowe Ranch near D'Hanis, TX | 1.566 | 434.8 | 15.7 | 0.531 |

## Limitations

- **Daily data, not hourly.** Fast basins respond within hours, which daily data cannot resolve.
- **Only 20 basins.** Too few to confirm a moderate relationship (roughly 60 or more would be needed for rho around 0.35).
- **One training run, one seed.** LSTM results vary between runs; published work averages several.
- **Simulation, not forecasting.** The model is driven by observed weather, not forecasts, and there is no comparison with National Weather Service forecasts.
- **Flashiness is mixed up with aridity and intermittent flow** in this sample.
- **NSE is a poor score for near-constant streams**, as the Rhoads Fork case shows.

## Next steps

1. Repeat on all 655 eligible basins, with several random seeds, and control for aridity and baseflow.
2. Use hourly data (e.g. hourly CAMELS-US forcing) so that fast-responding basins are resolved.
3. Compare ML lead-time skill with archived operational forecasts.
4. Predict **river stage** instead of discharge, for data-scarce basins like those in Sylhet, Bangladesh, where discharge is often not measured.

## Files

- `03_lstm_response_time.ipynb`: full notebook with code, explanations and figures
- `figures/`: NSE vs basin characteristics; hydrographs of the slowest and flashiest basins
- `results/results_20basins.csv`: the 20 basins with attributes, flashiness and test NSE
- `results/lstm_20basins.yml`: the exact NeuralHydrology configuration
- `results/basins.txt`: the 20 basin IDs used for training and testing

## How to run

Open the notebook in Google Colab, choose **Runtime > Change runtime type > T4 GPU**, and run the cells in order. It downloads CAMELS-US from Zenodo (about 3.4 GB, roughly 10 to 15 minutes) to Colab's temporary disk. Because of GPU non-determinism, a rerun can give slightly different NSE values.

## References

- Kratzert, F., Gauch, M., Nearing, G. and Klotz, D. (2022). NeuralHydrology: a Python library for deep learning research in hydrology. *Journal of Open Source Software*, 7(71), 4050.
- Newman, A. J. et al. (2015). Development of a large-sample watershed-scale hydrometeorological data set for the contiguous USA. *Hydrology and Earth System Sciences*, 19, 209-223.
- Addor, N. et al. (2017). The CAMELS data set: catchment attributes and meteorology for large-sample studies. *Hydrology and Earth System Sciences*, 21, 5293-5313.
- Baker, D. B. et al. (2004). A new flashiness index: characteristics and applications to midwestern rivers and streams. *Journal of the American Water Resources Association*, 40(2), 503-522.

## About this project

Built by Imranur Rahman (BSc Agricultural Engineering, Sylhet Agricultural University) using the NeuralHydrology documentation and tutorials, and AI-assisted coding. I have gone through every line and can explain the choices and results. Earlier projects: [Mississippi River streamflow trend](https://github.com/imranur-rahman13/mississippi-streamflow-trend), [low-cost stage sensor QC](https://github.com/imranur-rahman13/lowcost-stage-sensor-qc).
