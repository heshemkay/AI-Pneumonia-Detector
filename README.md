Data Curation & Stratified Split: Cleaned 5,856 Chest X-rays (1,350 Normal, 3,885 Pneumonia), 
filtered hidden metadata, and created a stratified 80/20 train-validation split while keeping 624 test scans isolated.
Test ROC-AUC: 0.9631 — strong diagnostic separation between healthy and infected lungs.
Pneumonia Sensitivity (Recall): ~100% — caught nearly every true pneumonia case out of 390 infected patients.
Normal Precision: 99% — scans cleared as "Normal" are 99% confirmed healthy, ensuring sick patients are not sent home untreated.
Specificity & Overall Accuracy: 62% Specificity / 86% Accuracy — cautious screening behavior flags ambiguous scans for clinician review.
<img width="2286" height="244" alt="image" src="https://github.com/user-attachments/assets/808b061c-64e3-4d74-934d-b34794a8f817" />
