# piml-chiller-digital-twin
Reproducible code for PIML chiller digital twin (supplementary code)
# PIML-Chiller-Digital-Twin

This repository contains reproducible code for:
**"Hybrid Physics-Informed Machine Learning Digital Twin for Energy Optimization of Legacy Water-Cooled Chillers in Arid Climates"**

## Contents
- `data/` : sample pilot-week dataset (50 rows excerpt from Supplementary S1)
- `src/main.py` : training pipeline for Physics-Informed Random Forest surrogate
- `requirements.txt` : Python dependencies

## Quick Start
1. Clone or download this repo
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run training example:
   ```bash
   python src/main.py --data data/pilot_week_sample.csv --out models/rf_model.joblib
   ```

## Citation
If you use this code, please cite the corresponding article and link to this repository.

pandas>=1.3
numpy>=1.20
scikit-learn>=1.0
joblib
