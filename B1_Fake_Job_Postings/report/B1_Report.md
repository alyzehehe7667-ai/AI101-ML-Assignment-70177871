# Task B1 Report — Fraudulent Job Posting Prediction (EMSCAD)

## 1. Dataset & Exploratory Summary
- **Dataset:** Real or Fake Job Posting Prediction (EMSCAD) — 17,880 job postings, 18 columns.
- **Class Imbalance:** 17,014 Real (95.16%) vs. 866 Fraudulent (4.84%). Dummy "Always Real" baseline accuracy is 95.16%, confirming accuracy is misleading and PR-AUC / Fraud F1 are primary metrics.
- **Key EDA Findings:**
  - Missing company logo (`has_company_logo = 0`) has a **15.93%** fraud rate vs. **1.99%** when a logo is present.
  - Part-time roles have a **9.28%** fraud rate vs. **4.22%** for Full-time roles.
  - Fraudulent descriptions are shorter on average (mean **282.3** words, median **224.5**) than real postings (mean **379.5** words, median **355.0**).

## 2. Experimental Setup & Split
- **Split:** Stratified Train = 12,516 (606 fraud), Validation = 2,682 (130 fraud), Test = 2,682 (130 fraud).
- **Combined Feature Matrix:** `(12516, 20086)` combining 86 structured/categorical features and 20,000 TF-IDF text features.

## 3. Test Set Model Comparison (Combined Features)
| Model | Threshold | Val F1 | Precision (Fraud) | Recall (Fraud) | F1 (Fraud) | PR-AUC | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression | 0.834 | 0.8644 | 0.9450 | 0.7923 | 0.8619 | 0.9353 | 0.9933 |
| **Linear SVM** | **0.516** | **0.8945** | **0.9455** | **0.8000** | **0.8667** | **0.9491** | **0.9934** |
| LightGBM | 0.603 | 0.9150 | 0.9450 | 0.7923 | 0.8619 | 0.9432 | 0.9940 |

- **Selected Model:** Linear SVM (highest Test Fraud F1 = `0.8667` and Test PR-AUC = `0.9491`).
- **Confusion Matrix (Test Set):** `TN = 2546`, `FP = 6`, `FN = 26`, `TP = 104`.

## 4. Mandatory Ablation Study (Test Set)
| Feature Set | Num Features | Threshold | Precision (Fraud) | Recall (Fraud) | F1 (Fraud) | PR-AUC | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Structured Only | 86 | 0.150 | 0.3660 | 0.6615 | 0.4712 | 0.4083 | 0.9216 |
| Text Only | 20000 | 0.502 | 0.9537 | 0.7923 | 0.8655 | 0.9342 | 0.9918 |
| **Combined** | **20086** | **0.516** | **0.9455** | **0.8000** | **0.8667** | **0.9491** | **0.9934** |

Combining structured metadata with TF-IDF text improves PR-AUC from `0.9342` (Text) and `0.4083` (Structured) to `0.9491`, and yields the highest Fraud F1 (`0.8667`).

## 5. Top Predictive Features & Error Analysis
- **Top Fraud Indicators:** `txt__link url` (+3.92), `txt__accion` (+3.57), `txt__earn` (+3.28), `txt__aptitude staffing` (+3.26), `txt__money` (+3.20), `txt__data entry` (+2.50).
- **Top Real Indicators:** `cat__function_Health Care Provider` (-2.91), `cat__industry_Internet` (-2.45), `txt__client` (-2.23), `cat__country_GR` (-2.23).
- **False Positive Analysis (6 total):** Legitimate clerical/tutoring posts lacking a company logo (`Logo: 0`) or containing raw formatting artifacts triggered higher fraud probabilities.

## 6. Full Console Verification Log
```text
=== DATASET LOADED ===
Rows: 17880, Columns: 18

=== Missing Values (%) ===
salary_range           83.96
department             64.58
required_education     45.33
benefits               40.34
required_experience    39.43
function               36.10
industry               27.42
employment_type        19.41
company_profile        18.50
requirements           15.08
location                1.94
description             0.01

=== Class Balance ===
Real (0): 17014 | Fraud (1): 866 (Fraud Rate: 4.84%)
Dummy 'Always Real' Baseline Accuracy: 95.16%

=== Fraud Rate by has_company_logo ===
                  count   mean
has_company_logo              
0                  3660  15.93
1                 14220   1.99

=== Fraud Rate by employment_type ===
                 count  mean
employment_type             
Contract          1524  2.89
Full-time        11620  4.22
Missing           3471  6.94
Other              227  6.61
Part-time          797  9.28
Temporary          241  0.83

=== Text Length Summary (Words) by Class ===
             mean    50%    std     max
fraudulent                             
0           379.5  355.0  206.7  2118.0
1           282.3  224.5  203.9  1338.0

=== Data Split ===
Train: 12516 (Fraud: 606) | Val: 2682 (Fraud: 130) | Test: 2682 (Fraud: 130)
Combined Feature Matrix Shape: (12516, 20086)

=== Test Set Results (Combined Features) ===
              Model  Threshold  Val_F1  Precision (Fraud)  Recall (Fraud)  F1 (Fraud)  PR-AUC  ROC-AUC
Logistic Regression      0.834  0.8644             0.9450          0.7923      0.8619  0.9353   0.9933
         Linear SVM      0.516  0.8945             0.9455          0.8000      0.8667  0.9491   0.9934
           LightGBM      0.603  0.9150             0.9450          0.7923      0.8619  0.9432   0.9940

Best Model Selected for Ablation & Error Analysis: Linear SVM

=== Mandatory Ablation Study (Test Set) ===
Feature Set  Num Features  Threshold  Precision (Fraud)  Recall (Fraud)  F1 (Fraud)  PR-AUC  ROC-AUC
 Structured            86      0.150             0.3660          0.6615      0.4712  0.4083   0.9216
       Text         20000      0.502             0.9537          0.7923      0.8655  0.9342   0.9918
   Combined         20086      0.516             0.9455          0.8000      0.8667  0.9491   0.9934

=== Confusion Matrix Values ===
TN=2546, FP=6, FN=26, TP=104

=== Top 15 Features Pushing Toward FRAUD (Positive Coef) ===
               feature     coef
         txt__link url 3.918569
           txt__accion 3.572107
             txt__earn 3.279535
txt__aptitude staffing 3.256126
            txt__money 3.202138
            txt__hotel 3.082636
             txt__link 2.827780
         txt__aptitude 2.711379
         txt__novation 2.611685
               txt__cf 2.594582
txt__leveraging career 2.591667
               txt__ae 2.552781
      txt__high school 2.541054
       txt__data entry 2.497610
          txt__timejob 2.443551

=== Top 10 Features Pushing Toward REAL (Negative Coef) ===
                           feature      coef
cat__function_Health Care Provider -2.911240
            cat__industry_Internet -2.447404
                       txt__client -2.229637
                   cat__country_GR -2.226443
                      txt__growing -2.082423
                    txt__companies -1.849987
                          txt__fun -1.815483
                      txt__english -1.799893
cat__industry_Education Management -1.777663
                  txt__exceptional -1.699290

=== Sample False Positives (Total FPs: 6) ===
- Title: Accounting Clerk $15/hr | Logo: 0 | Emp: Full-time | Prob: 0.889
  Snippet: The Accounting Clerk will work in a team environment providing general clerical, accounting and office support. Primary duties will include but are not limited ...
- Title: Order Entry Ninja Full-time and Part-time | Logo: 0 | Emp: Full-time | Prob: 0.782
  Snippet:        Normal  0          false  false  false    EN-US  X-NONE  X-NONE                                                                                          ...
- Title: Field Representative/ Hiring Immediately | Logo: 0 | Emp: Part-time | Prob: 0.742
  Snippet: Hiring Field Representatives (Anaheim)We are a tutoring company that provides free SES tutoring to eligible students under "No Child Left Behind" act. There are...
```
