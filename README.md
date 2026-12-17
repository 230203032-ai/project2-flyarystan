# FlyArystan — Flight Delay Analysis

## Project Overview

This project analyses possible factors associated with flight departure delays at FlyArystan.

The main focus is on previous flight arrival delays, aircraft turnaround and peak travel periods.

## Dataset

The project uses 1,200 simulated flight records covering June–August 2026.

The dataset is simulated and does not contain actual FlyArystan flight-level operational records.

## Research Hypotheses

**Hypothesis 1:** Previous flight arrival delays are associated with the departure delay of the next flight.

**Hypothesis 2:** Peak and off-peak periods are associated with the departure status of the next flight.

## Statistical Results

- Independent Samples t-test: p-value = 0.00000011165.
- Chi-square test: p-value = 0.0029801.

Both tests showed statistically significant results in the simulated dataset.

## Project Files

- `data_raw.csv` — original simulated data.
- `data_clean.csv` — prepared dataset.
- `analysis.xlsx` — Excel workbook with dataset and statistical analysis.
- `data_note.pdf` — data sources, assumptions and limitations.
- `memo.pdf` — final analytical memo.

## Limitations

The dataset is simulated. The results show relationships within the simulation and must not be interpreted as actual FlyArystan operational performance.
