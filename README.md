# Confidence Without Correction?

Code for the paper "Confidence Without Correction? Auditing Whether AI Explanations Flag Dermatology Errors Across Skin Types" by Raisa Nusrat Chowdhury.

## Notebook
`Confidence_Without_Correction_audit_FULL (2).ipynb` runs the full audit in Google Colab and includes the outputs from the final run:
- ResNet-50 classifier (benign / malignant / non-neoplastic) trained on Fitzpatrick17k
- Grad-CAM heatmaps with a weight-randomization sanity check
- Concept model trained on SkinCon expert labels
- Error detectors (confidence, heatmap, concept) compared by AUROC with bootstrap 95% CIs, overall and by Fitzpatrick group (I–II, III–IV, V–VI)
- Simulated reviewer at 10%, 20% and 30% rejection budgets
- Leakage controls: near-duplicate grouping and a single-use test set

## How to run
1. Open the notebook in Google Colab and set Runtime → Change runtime type → T4 GPU.
2. Put the Fitzpatrick17k image zip in your Google Drive (the notebook finds it automatically).
3. Click Runtime → Run all. Results are saved to `MyDrive/derm_audit_full`.

## Data 
- Fitzpatrick17k labels: https://github.com/mattgroh/fitzpatrick17k
- Fitzpatrick17k images: available from the dataset authors through the request form linked on that page
- SkinCon concept labels: https://skincon-dataset.github.io
-`results/` and `figs/` contain the output tables and figures from the final run reported in the paper.
