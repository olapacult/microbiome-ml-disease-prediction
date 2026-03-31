# Do Bacteria Know Your Diagnosis? 
A machine learning project predicting disease from gut microbiome data (CAMDA 2025 Challenge) using a Random Forest classifier and multi-modal features, including taxonomic and functional profiles.

## Dataset
- **Source:** CAMDA 2025 Gut Microbiome Health Index Challenge
- **Samples:** 4,398 total (1,645 healthy, 2,753 diseased)
- **Features:** 1,211 bacterial species (taxa) and 619 metabolic pathways
- **Preprocessing:** Removed zero-value taxa/pathways, filtered diseases with <100 samples, outlier removal
  
## Methods
- **Model:** Random Forest classifier
- **Hyperparameter tuning:** RandomizedSearchCV
- **Features used:** Taxonomic + functional (combined)
- **Evaluation metrics:** AUC, F1-score, Recall, Confusion Matrix
- **Pipeline:** Data filtering -> dimension reduction -> iterative training/test split

## Results
- Taxa features alone gave better predictive performance than pathways alone
- Combining taxa + pathways: AUC = 0.74 -> 0.76 after hyperparameter tuning
- Data cleaning significantly improved F1-score and Recall
- Findings suggest microbiome alone is **not sufficient**; integration with clinical/environmental data needed

## Future Work

Potential directions for further development include:

- **Testing alternative models:** Explore other machine learning approaches (e.g., XGBoost, LightGBM, deep learning models) to capture more complex patterns.
- **Feature selection and engineering:** Identify the most predictive bacterial species and pathways to streamline models and improve interpretability.

## Conclusion
- Gut microbiome data has diagnostic potential
- Random Forest works well for non-linear relationships
- Accurate prediction requires careful data collection and preprocessing
- Future work: integrate additional clinical and environmental factors

## Authors
- Marta Kowalska — Jagiellonian University, Department of Cell Biochemistry, Poland
- Aleksandra Pacułt — Jagiellonian University, Poland
- Patryk Rachwał — Jagiellonian University, Poland
- Anna Wierzbicka — Jagiellonian University, Poland

## Acknowledgements
We would like to thank Mr. Adrian Kania from the Department of Computational Biophysics and Bioinformatics, Jagiellonian University, for his invaluable help and support.

## References
1. Hou, K., Wu, ZX., Chen, XY. et al. *Microbiota in health and diseases.* Sig Transduct Target Ther 7, 135 (2022).  
2. King CH, Desai H, Sylvetsky AC, LoTempio J, et al. *Baseline human gut microbiota profile in healthy people.* PLoS One. 2019;14(9):e0206484.

Project completed as part of the CAMDA 2025 Gut Microbiome Health Index Challenge
