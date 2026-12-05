# Evidence status

Every statement about VitaSensor in this repository falls into one of three groups. This page lists them so a reader can see which is which.

## Published and sourced

| Statement | Source |
|---|---|
| In vitro, 50–300 mg/dL range; linear phase sensitivity 1.59 × 10⁻² ° (mg dL⁻¹)⁻¹; detection limit ≈ 12 mg/dL; gradient-boosting regression improved prediction accuracy by more than 20% | Published abstract, Kopp, *Biosens. Bioelectron. X* 28, 100725 (2025), [doi:10.1016/j.biosx.2025.100725](https://doi.org/10.1016/j.biosx.2025.100725) |
| Photoresponsivity 0.15 mA/W at 1 V; photocurrent maximum at 150°; 36–180 mg/dL extended to 1080 mg/dL; detection sensitivity 1.59° (mg/dL)⁻¹ | Yau 2024 research report |
| Flexible GeSe photodetectors on PET with cross-finger electrodes | Yau 2024 report; ACE 2024 paper |
| In vitro R² = 0.96, MAE = 8.6 mg/dL and RMSE = 11.2 mg/dL | Published abstract, Kopp (2025) |

The two sensitivity values (1.59 × 10⁻² ° per mg/dL in 2025, 1.59° per mg/dL in 2024) come from different documents and measurements and are kept separate on [thevitasensor.com](https://thevitasensor.com/technology/). They should not be compared directly.

## Built and shown

| Statement | Evidence |
|---|---|
| Five third-generation laboratory prototype enclosures exist | Photographs in the README |

## Not established

| Statement | Why |
|---|---|
| Accuracy or sensitivity of the generation-3 hardware | Not characterized in a published study |
| Any performance in people | No clinical study; no human trial; not a medical device |
| Regulatory status of any kind | None |
| Comparison with commercial devices | No head-to-head measurement exists |

## Scope of the underlying laboratory work

- Glucose solutions in water, not blood, interstitial fluid or skin.
- The results come from laboratory GeSe photodetectors on the bench, not from the generation-3 enclosure.
- Temperature, humidity and interferent dependence are not reported in the sources listed above.
- The paper's abstract does not define the baseline for the "more than 20%" improvement or the train/test split; this repository does not restate them. The [GeSe analysis repository](https://github.com/maximilian-kopp/gese-glucose-biosensor) includes a leave-one-concentration-out comparison that illustrates how the choice of validation changes what an error figure means.

## Earlier text corrected

A previous version of `docs/architecture.md` quoted R² = 0.94 and described a mobile application, adaptive motion-artifact filtering and a skin-contact flexible wearable. None of these has a published source or a built counterpart, and they were removed.
