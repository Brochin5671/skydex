---
id: tess-independent-search-2-more-candidates-2027
name: 2 more planet candidates from an independent TESS search
batch_count: 2
short_description: "2 possible planets, about 5 times as wide as Earth, with years of about 25 and 36 days"
claim: An independent search of TESS-SPOC light curves gives 2 more transiting planet candidates, TIC 403992654 (HD 338121) at 25.12 days and TIC 155169961 at 36.26 days, with radii of 4.8 and 5.0 Earths.
claim_type: new discovery
kind: exoplanet
uat:
  - Exoplanets
  - Transit photometry
moving: false
discoverer: "Maxim Brochin (@Brochin5671)"
discovered_date: "2027-01-01"
viewer: data-plot
images:
  cutout: null
  fov_arcsec: 90
  survey: dss2
coords:
  ra_deg: 289.27112
  dec_deg: 26.09818
  epoch_mjd: null
identifiers:
  - "TIC 403992654"
  - "HD 338121"
  - "Gaia DR3 2024153357174936832"
  - "BD+25 3776"
  - "TYC 2128-964-1"
  - "TIC 155169961"
  - "Gaia DR3 1934912969058484992"
  - "TYC 3228-2769-1"
summary_rows:
  - label: paper
    value: "https://doi.org/10.5281/zenodo.25859275"
  - label: shown here
    value: "TIC 403992654"
    dim: "HD 338121"
  - label: period
    value: "25.12 d"
  - label: radius
    value: "4.8 Earths"
    dim: "if the transit is on this star"
  - label: next transit
    value: "2027-01-19 05:02 UTC"
    dim: "±0.4 h"
viewer_data:
  plot:
    made_from: {"file": "findings/code/tess-independent-search-2-more-candidates-2027/transit-2.csv", "x": "hours", "y": ["brightness"], "line": ["model"], "err": "error"}
    mode: "scatter"
    x_label: "Hours from mid-transit"
    y_label: "Change in brightness (ppm)"
    series:
      - label: "Measured"
        style: points
        points:
          [[-15.76, -91.5, 145.6], [-14.68, -16.1, 84.2], [-13.59, -33.2, 87], [-12.5, -42.6, 88.1], [-11.41, 36.8, 88.2], [-10.33, 1.5, 120.9], [-9.24, 83.4, 103.6], [-8.15, 50.9, 101.6],
           [-7.07, -69.2, 107.2], [-5.98, -57.9, 91.3], [-4.89, 35.3, 85.9], [-3.81, -195.9, 146], [-2.72, -839.1, 76.9], [-1.63, -1096.1, 63.1], [-0.54, -1112.1, 74.7], [0.54, -1212.2, 77],
           [1.63, -1056.7, 110.9], [2.72, -906.2, 117], [3.81, -87.2, 106.1], [4.89, 30.2, 96.8], [5.98, 4, 77.7], [7.07, 217.1, 85.6], [8.15, 1.1, 91.1], [9.24, 33.4, 88],
           [10.33, -216.7, 97.8], [11.41, 95.2, 85.4], [12.5, -75.2, 94.1], [13.59, -2, 85], [14.68, 95.9, 110.2], [15.76, 53.7, 90.6]]
      - label: "Transit model"
        style: line
        points:
          [[-17.99, 0], [-3.6, 0], [-3.45, -206.2], [-2.85, -1030.9], [-2.7, -1078], [2.7, -1078], [2.85, -1030.9], [3.45, -206.2],
           [3.6, 0], [17.99, 0]]
reproduce:
  command: null
  files:
    - path: findings/code/tess-independent-search-2-more-candidates-2027/transit-2.csv
      label: The numbers in the chart
    - path: findings/code/tess-independent-search-2-more-candidates-2027/candidates.csv
      label: Both candidates and 2 weaker ones, with next transits
    - path: findings/code/tess-independent-search-2-more-candidates-2027/rediscoveries.csv
      label: Independent rediscoveries, with who published each first
  repo: https://github.com/Brochin5671/dipscan/tree/v1.2.1
  data_inputs: "TESS-SPOC light curves, sectors 1 to 86, from MAST"
credit:
  observed_by: "NASA TESS mission"
  measured_by: "Maxim Brochin, from TESS-SPOC light curves"
  found_by: "Maxim Brochin"
data:
  survey: "TESS"
  release: "TESS-SPOC light curves, sectors 1 to 86 (MAST)"
  usage_rules: "Public data"
known_check:
  date: "2026-12-31"
  sources: ["ExoFOP", "Zenodo", "GitHub", "Skydex", "SIMBAD", "arXiv", "OpenAlex", "Planet Hunters TESS forum"]
  result: "No earlier claim found for these signals. Signals others published first are listed with credit in the paper."
reported_to: "Zenodo, https://doi.org/10.5281/zenodo.25859275"
---

## Plain-language summary
These are 2 stars that dim a little at regular times, which could be planets passing in front of them. If they are real, the planets are about 5 times as wide as Earth, and they go around their stars in 25 and 36 days. The full paper is on Zenodo: [doi.org/10.5281/zenodo.25859275](https://doi.org/10.5281/zenodo.25859275).

## Introduction
This is a follow-up to [my first 8 candidates](https://skydex.org/tess-independent-search-planet-candidates-2026). TESS watches most of the sky for about 27 days at a time, so planets with periods like these show few transits and are easily missed. I made DipScan, a custom program that searches for them automatically.

## Methods
I searched the remaining 123,319 stars in TESS-SPOC sectors 1 to 86, which completes the search of 215,199 stars. DipScan finds repeating transits with the Transit Least Squares 2.0 library, for periods of 10 to 200 days. I took out likely eclipsing binaries and listed objects, then judged 65 signals by eye without the star's name, with artificial signals mixed in (10 of 11 judged correctly). Both candidates passed LEO-vetter and TRICERATOPS (false positive probability under 50%, and under 10% for a nearby star).

As a control, 4 of 3,466 light curves with no planet gave a signal, before judging. Claude (Anthropic) was used to assist with the analysis. I did all of the visual vetting.

## Results
| Star | Period (days) | Radius (Earths) | Transits | FPP | Next transit (UTC) |
|---|---|---|---|---|---|
| TIC 403992654 | 25.12 | 4.8 | 3 | 0.085% | 2027-01-19 05:02 |
| TIC 155169961 | 36.26 | 5.0 | 4 | 4.4% | 2027-01-31 07:47 |

FPP is the false positive probability from TRICERATOPS. The chart shows TIC 403992654, which dims by 0.11% for 7.2 hours every 25.12 days. DipScan used three of its transits, and I found two more at the predicted times, one of them in light that is flagged as unreliable.

I also found 4 signals that others had published first. They are independent rediscoveries, and the attached list credits each one. The paper also has 2 weaker candidates.

## Discussion
Neither is confirmed. The false positive probability does not count noise, and it uses no high-resolution imaging, which would rule out close companion stars. TIC 403992654 meets the limits of Giacalone et al. (2021) for a likely planet, and TIC 155169961 just misses them. Observing the next transits from the ground would show whether they repeat on time and on the right star.
