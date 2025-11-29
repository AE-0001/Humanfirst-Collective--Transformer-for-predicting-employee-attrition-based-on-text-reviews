# Humanfirst-Collective--Transformer-for-predicting-employee-attrition-based-on-text-reviews
The hybrid model integrates textual embeddings from
DistilBERT with engineered numeric features, capturing
both linguistic and behavioural indicators of burnout.​

A feedforward network processes numeric inputs. The
model freezes most of the DistilBERT layers to optimize
training efficiency while fine-tuning the top layers for
domain-specific adaptation.​

Inference: The high F1 score and ROC-AUC indicate strong
overall classification and excellent discrimination ability.​

Precision: 0.9118069520252801
Recall: 0.9360070775582424
F1 Score: 0.9237485448195576
ROC-AUC: 0.9959397168784876

