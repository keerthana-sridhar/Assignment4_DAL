# Fraud Detection with GMM + CBU Rebalancing

## Overview
This project benchmarks **Logistic Regression** for fraud detection on an **extremely imbalanced dataset** (Non-Fraud : Fraud ≈ 577.88 : 1).  
We compare three setups:  
- **Baseline** (original imbalanced data)  
- **CBU** (Clustering-Based Undersampling) → undersample majority to 80% using 5 clusters, proportional to cluster weights  
- **GMM + CBU** → fit a Gaussian Mixture Model on minority class and generate synthetic frauds until balanced  

---

## Methods
1. **Preprocessing:** scaling, stratified splits (train/val/test).  
2. **CBU:** KMeans (k=5) → undersample majority to 80%, keeping cluster proportions.  
3. **GMM Oversampling:**  
   - Fit GaussianMixture on minority data.  
   - Optimal `k` chosen via **AIC/BIC**.  
   - Sample synthetic frauds until balance.  
4. **Training:** Logistic Regression on each dataset.  
5. **Evaluation:** Precision, Recall, F1 on fraud class.  

---

## Results (Fraud Class)

| Method       | Precision | Recall | F1   |
|--------------|-----------|--------|------|
| Baseline     | 0.726     | 0.626  | 0.672|
| GMM         | 0.082     | 0.878  | 0.151|
| GMM+CBU      | 0.083     | 0.878  | 0.152|

**Key takeaways:**  
- Baseline: high precision, misses many frauds.  
- GMM: recall ↑ (0.878), but precision ↓.  
- GMM+CBU: slightly better F1 than CBU, preserves recall.  

---

## Conclusion
- **GMM oversampling** generates realistic synthetic frauds and improves minority detection.  
- **CBU + GMM** is recommended when recall is critical (e.g., fraud detection, disease diagnosis).  
- Tradeoff: more false positives, but fewer missed frauds.  

---
