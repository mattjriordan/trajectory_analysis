# Following the Path: Predicting U.S. Hurricane Damage from Storm Tracks

**Matthew Riordan with Dr. Ignacio Segovia-Dominguez**
School of Mathematical and Data Sciences, West Virginia University (DSCI 450)

A storm's category doesn't tell you what it will cost. In 2025, Tropical Storm Chantal caused about $500 million in U.S. damage, while Hurricane Erin, a major hurricane with 140 kt winds, caused about $3 million. What matters is where a storm goes: whether it reaches the U.S., how strong it is at landfall, and how long it stays near the coast.

This project asks: **using only a storm's public NOAA best-track record, how well can we predict (1) whether it causes U.S. damage and (2) how much?**

## Results at a glance

Evaluated with cross-validation grouped by season, and an out-of-time test that trains on earlier seasons and predicts 2023–2025.

| | Metric | Cross-validation | 2023–2025 test |
|---|---|---|---|
| **Stage 1:** any damage? | ROC-AUC, model | **0.98** | **0.94** |
| | ROC-AUC, rule "U.S. landfall means damage" | 0.92 | 0.88 |
| **Stage 2:** how much? | R² on log damage | 0.72 | 0.62 |
| | Spearman rank correlation | 0.86 | 0.89 |
| | Typical error (multiplicative factor) | ×2.3 | ×2.2 |

- **Damage tiers:** of the 37 damaging storms, 62% (23) are predicted in the exact damage tier (none, under $100M, up to $1B, up to $10B, over $10B), and 36 of 37 are within one tier.
- **Close calls:** Debby ($2.1B predicted vs. $2.5B actual) and Milton ($45.5B vs. $34.3B).
- **Biggest miss:** Helene ($15.0B predicted vs. $78.7B actual). Most of its damage came from inland flooding in the Appalachians, which track data can't see.
- **What drives the predictions:** wind speed at U.S. landfall dominates how *much* damage a storm causes; storm size and hours near the coast matter most for *whether* it causes any.

Dollar figures are in 2024 dollars; 2025 storms are unadjusted.

## Data

The notebook downloads everything itself; there is nothing to download by hand.

| Source | Used for |
|---|---|
| [NOAA HURDAT2](https://www.nhc.noaa.gov/data/#hurdat) Atlantic best tracks, 1991–2025 (576 storms, 17,317 six-hourly records) | Storm features |
| [NHC Tropical Cyclone Reports](https://www.nhc.noaa.gov/data/tcr/) season tables | U.S. damage per storm (the target) |
| [FRED CPIAUCSL](https://fred.stlouisfed.org/series/CPIAUCSL), with a built-in BLS CPI-U table as backup | Inflation adjustment |
| [Natural Earth](https://www.naturalearthdata.com/) country outlines | Landfall country and distance to the U.S. coast |

Damage values are available for 2005 and 2020–2025, so the modeling set is **151 storms, 37 with U.S. damage**. U.S. damage includes Puerto Rico and the U.S. Virgin Islands.

## Method

1. **Features (about 25 per storm)** from each best track:
   - *Where it formed:* genesis latitude, longitude and day of year.
   - *How strong it got:* peak wind, minimum pressure, accumulated cyclone energy (ACE), duration, size (34 kt wind radius).
   - *U.S. exposure:* landfall wind, pressure and location; closest distance to the U.S.; hours within 100 and 250 km of the coast; forward speed near the U.S.

   Distances use a haversine nearest-neighbor search over 5,841 U.S. coastline points.
2. **Two-stage (hurdle) model**, because most storms cause $0 and the rest span five orders of magnitude:

   E[damage] = P(damage > 0) × E[damage | damage > 0]

   - *Stage 1:* gradient-boosted tree classifier (class-weighted) predicts whether there is any U.S. damage.
   - *Stage 2:* gradient-boosted tree regressor on log(1 + damage), fit to damaging storms only, with Duan's smearing correction when converting back to dollars.
   - Both use scikit-learn's histogram-based gradient boosting (300 trees of depth 3, learning rate 0.05).
3. **Validation:** cross-validation grouped by season (no season appears in both training and test data), an out-of-time test on 2023–2025, and a baseline rule "U.S. landfall means damage."

## Running it

All results above were produced by running `hurricane_damage_prediction.ipynb` in **Google Colab** on a standard CPU runtime (no GPU needed). A full run takes a few minutes.

1. Open `hurricane_damage_prediction.ipynb` in [Colab](https://colab.research.google.com/) (File → Open notebook → GitHub, or File → Upload notebook).
2. Choose **Runtime → Run all**.

Downloaded files are cached in `/content/nhc_cache`, so reruns in the same session are fast. Settings are in the configuration cell near the top:

| Setting | Default | Meaning |
|---|---|---|
| `FIRST_SEASON`, `LAST_SEASON` | 1991, 2025 | Seasons to load |
| `FEATURE_MODE` | `"full"` | `"full"` uses the whole track (a rapid post-event estimate); `"early"` uses only the first `EARLY_HOURS` after formation (a true forecast, and much harder) |
| `EARLY_HOURS` | 48 | Hours of track used in `"early"` mode |
| `HOLDOUT_SEASONS` | 2023–2025 | Out-of-time test seasons |
| `REFRESH_CACHE` | `False` | Set `True` to download everything again |

The notebook can also run locally with Python 3.10+:

```bash
pip install requests beautifulsoup4 lxml shapely scikit-learn pandas matplotlib scipy jupyter
jupyter notebook hurricane_damage_prediction.ipynb
```

The notebook saves storm features and predictions as CSV files in `hurricane_damage_outputs/`.

## Limitations

- **Only 7 seasons have damage labels.** Most older TCR season tables have no U.S. damage values.
- **Damages are adjusted for inflation, but not for growth in coastal population and property.** A storm hitting the same place today would cost more than the same storm decades ago.
- **Track data can't see rainfall flooding or storm surge directly**, which is why Helene and Chantal were underpredicted.
- **The target counts only U.S. losses**, so storms that devastated other countries (for example, Melissa in 2025) show $0 here.

## Future work

- Add damage labels for more seasons and normalize for coastal growth (Weinkle et al., 2018).
- Add population and housing value near landfall, and storm-total rainfall.
- Evaluate the `"early"` forecast mode with environmental data such as sea surface temperature and wind shear.

## References

- Landsea, C. W., & Franklin, J. L. (2013). Atlantic hurricane database uncertainty and presentation of a new database format. *Monthly Weather Review*, 141.
- Friedman, J. H. (2001). Greedy function approximation: a gradient boosting machine. *Annals of Statistics*, 29(5).
- Ke, G., et al. (2017). LightGBM: a highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems*, 30.
- Duan, N. (1983). Smearing estimate: a nonparametric retransformation method. *Journal of the American Statistical Association*, 78.
- Weinkle, J., et al. (2018). Normalized hurricane damage in the continental United States 1900–2017. *Nature Sustainability*, 1.
