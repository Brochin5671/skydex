---
id: tess-independent-search-planet-candidates-2026
name: 8 planet candidates from an independent TESS search
batch_count: 8
short_description: "8 possible planets, 2.6 to 3.9 times as wide as Earth, with years of about 20 to 63 days"
claim: An independent search of TESS-SPOC light curves gives 8 transiting planet candidates with periods of 20 to 63 days and radii of 2.6 to 3.9 Earths, each with at least seven transits.
claim_type: new discovery
kind: exoplanet
uat:
  - Transit photometry
  - Exoplanet detection methods
moving: false
discoverer: "Maxim Brochin (@Brochin5671)"
discovered_date: "2026-12-31"
viewer: data-plot
coords:
  ra_deg: 86.9228
  dec_deg: -62.44962
  epoch_mjd: null
identifiers:
  - "TIC 149600256"
  - "TIC 154906775"
  - "TIC 229616260"
  - "TIC 459981676"
  - "TIC 264402311"
  - "TIC 356699892"
  - "TIC 140864913"
  - "TIC 424426625"
summary_rows:
  - label: shown here
    value: "TIC 149600256"
    dim: "15 transits"
  - label: period
    value: "31.54 d"
  - label: radius
    value: "3.9 Earths"
    dim: "if the transit is on this star"
  - label: next transit
    value: "2027-01-20 20:14 UTC"
    dim: "±1.9 h"
viewer_data:
  plot:
    made_from: {"file": "findings/code/tess-independent-search-planet-candidates-2026/transit.csv", "x": "hours", "y": ["brightness"], "line": ["model"], "err": "error"}
    mode: "scatter"
    x_label: "Hours from mid-transit"
    y_label: "Change in brightness (ppm)"
    series:
      - label: "Measured"
        style: points
        points:
          [[-11.9, 125.2, 154.2], [-11.08, -40.5, 141.6], [-10.26, -159, 164], [-9.44, 42.8, 145.3], [-8.62, 154.9, 159.6], [-7.8, -135.4, 135.5], [-6.98, 96.6, 164], [-6.16, 242, 161.3],
           [-5.34, -49.2, 190.6], [-4.51, -0.8, 137], [-3.69, 27.5, 125.1], [-2.87, 42.8, 166.1], [-2.05, -801.7, 165.4], [-1.23, -1000.5, 151.2], [-0.41, -934.5, 121.6], [0.41, -1106.4, 162.9],
           [1.23, -1070.5, 159.1], [2.05, -1248.8, 138.2], [2.87, -233.1, 149.4], [3.69, -163.9, 138.4], [4.51, -39.4, 156.6], [5.34, 141.6, 142.2], [6.16, -146.3, 147.5], [6.98, 137.5, 137.3],
           [7.8, 50.1, 156.3], [8.62, -30.5, 149], [9.44, 109.9, 140.8], [10.26, 141.2, 165.1], [11.08, -249.7, 122.5], [11.9, 259.9, 170.8]]
      - label: "Transit model"
        style: line
        points:
          [[-12.95, 0], [-2.59, 0], [-2.37, -743], [-2.27, -984.4], [2.27, -984.4], [2.37, -743], [2.59, 0], [12.95, 0]]
reproduce:
  command: null
  files:
    - path: findings/code/tess-independent-search-planet-candidates-2026/transit.csv
      label: The numbers in the chart
    - path: findings/code/tess-independent-search-planet-candidates-2026/candidates.csv
      label: All 8 candidates, with next transits
    - path: findings/code/tess-independent-search-planet-candidates-2026/rediscoveries.csv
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
reported_to: "not yet"
---

## Plain-language summary
These are 8 stars that dim a little at regular times, which could be planets passing in front of them. If they are real, the planets are 2.6 to 3.9 times as wide as Earth, and each goes around its star in 20 to 63 days.

## Introduction
TESS watches most of the sky for about 27 days at a time, so planets with periods like these show few transits and are easily missed. I made DipScan, a custom program that searches for them automatically.

## Methods
I searched 91,880 stars in TESS-SPOC sectors 1 to 86. DipScan finds repeating transits with the Transit Least Squares 2.0 library, for periods of 10 to 200 days. I took out likely eclipsing binaries and listed objects, then judged each signal by eye without the star's name, with artificial signals mixed in (32 of 34 judged correctly). Every candidate passed LEO-vetter and TRICERATOPS (false positive probability under 50%, and under 10% for a nearby star).

As a control, 7 of 2,992 light curves with no planet gave a signal, before judging. Claude (Anthropic) was used to assist with the analysis. I did all of the visual vetting.

## Results
The table lists all 8 candidates, with the next transit of each. The chart shows TIC 149600256, which dims by 0.10% for 5.2 hours every 31.54 days. That is a radius of 3.9 Earths, and its false positive probability is 0.8%.

I also found 18 signals that others had published first. They are independent rediscoveries, and the attached list credits each one. The paper also has 8 weaker candidates: https://doi.org/10.5281/zenodo.25845100

## Discussion
None of these is confirmed, and 123,319 more stars are still being searched. The false positive probabilities run between 0.8% and 7%, and they do not count noise, so some may be eclipsing binaries or noise. They use no high-resolution imaging, which would rule out close companion stars. Observing the next transit of each from the ground would show whether it repeats on time and on the right star.
