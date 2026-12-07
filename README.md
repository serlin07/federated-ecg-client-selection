# Federated ECG Client Selection

Research code and summary results for a five-seed PTB-XL study comparing client-selection methods for federated ECG classification.

## Notebooks

- `notebooks/fuzzy_cnn_refined_cells.ipynb` — federated experiment and analysis.
- `notebooks/Fuzzy_CNN_FedProx_Experiment_normalized_control.ipynb` — normalized centralized control and related evaluation.

## Results

### Refined V2

- `results/refined_v2/test_metrics_by_seed.csv`
- `results/refined_v2/paired_inference.csv`
- `results/refined_v2/selection_frequency_and_best_rounds_by_seed.csv`
- `results/refined_v2/selection_frequency_and_best_rounds_summary.csv`

### Normalized refined V3

- `results/refined_v3_norm/test_metrics_by_seed.csv`
- `results/refined_v3_norm/paired_inference_v3_vs_v2.csv`

## Data

The PTB-XL dataset is not included. The notebooks expect the dataset and saved normalization statistics to be available separately in Google Drive.

## Notes

The results CSVs contain summary metrics and comparisons. Model checkpoints and raw ECG data are not included.
