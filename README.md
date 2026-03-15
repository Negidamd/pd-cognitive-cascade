# PD Cognitive Cascade Staging Calculator

An interactive clinical research tool that estimates a Parkinson's disease patient's position in the biomarker cascade leading to cognitive impairment, based on the Disease Event-Based Model (DEBM).

## Overview

This calculator implements the DEBM from our analysis of the PPMI cohort (N = 1,873), which identified the temporal ordering of 13 biomarker abnormality events in the cascade leading to cognitive impairment in PD:

1. Motor dysfunction (MDS-UPDRS III)
2. Depressive symptoms
3. Subjective cognitive complaints
4. Apathy
5. Global cognitive decline (MoCA)
6. Autonomic dysfunction (SCOPA-AUT)
7. Executive function (Semantic Fluency)
8. Attention/Working Memory (Letter-Number Sequencing)
9. Processing speed (Symbol Digit Modalities)
10. Visuospatial function (Judgment of Line Orientation)
11. Episodic memory (HVLT-R Total Recall)
12. Episodic memory (HVLT-R Delayed Recall)
13. RBD symptoms (RBDSQ)

## How It Works

For each biomarker entered, the tool computes P(event has occurred | biomarker value) using Gaussian mixture models fitted from:
- **Normal distribution**: Healthy controls from PPMI (N = 340)
- **Abnormal distribution**: Most affected PD patients from PPMI (N = 1,533)

The patient is then assigned the DEBM stage (0–13) that maximizes the likelihood of their event probability profile given the estimated sequence.

## Usage

Enter available biomarker values. The calculator works with as few as 3 inputs, though more complete data yields more reliable staging.

**Cognitive scores should be demographically corrected:**
- T-scores (DVT): mean = 50, SD = 10
- Scaled scores (DVS): mean = 10, SD = 3

## Disclaimer

This tool is for **research and educational purposes only**. It is based on population-level models and should not be used for individual clinical decision-making without physician oversight.

## Citation

Negida A. Temporal Ordering of Biomarker Abnormality Events Leading to Cognitive Impairment in Parkinson's Disease: A Disease Event-Based Model Analysis of the PPMI Cohort. 2026.

## Data Source

Data used in the preparation of this tool were obtained from the Parkinson's Progression Markers Initiative (PPMI) database (www.ppmi-info.org). PPMI is funded by The Michael J. Fox Foundation for Parkinson's Research.

## License

MIT License
