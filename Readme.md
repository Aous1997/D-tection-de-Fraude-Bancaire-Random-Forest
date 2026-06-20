# Détection de Fraude Bancaire — Random Forest

![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Terminé-success)

---

## Description

Détection de transactions frauduleuses sur 284,807 opérations
bancaires réelles en utilisant Random Forest.
Traitement du déséquilibre extrême des classes (0.17% de fraudes),
comparaison avec et sans rééquilibrage, et analyse des features
discriminantes anonymisées par PCA.

> Projet portfolio — classification binaire sur dataset
> déséquilibré, compétence très demandée en entreprise.

---

## Dataset

| Indicateur | Valeur |
|---|---|
| Source | Kaggle — ULB Machine Learning Group |
| Transactions | 284,807 |
| Fraudes | 492 (0.173%) |
| Features | 30 (V1-V28 + Amount + Time) |
| Déséquilibre | 1 fraude / 577 normales |

---

## Particularité des fraudes détectées

```
Montant moyen fraude  : 122.21€
Montant médian fraude : 9.25€

Les fraudeurs testent avec de petits montants.
Le modèle détecte une fraude de 0.01€
grâce aux features comportementales (V17, V14)
et non pas grâce au montant.
```

---

## Performances des modèles

| Métrique | Sans balanced | Avec balanced |
|---|---|---|
| Accuracy | 0.9996 | 0.9993 |
| Precision | 0.9405 | 0.8000 |
| Recall | 0.8061 | 0.8163 |
| F1-Score | 0.8681 | 0.8081 |
| AUC-ROC | 0.9741 | 0.9812 |

## Matrices de confusion

| | Sans balanced | Avec balanced |
|---|---|---|
| Fraudes détectées (TP) | 79/98 | 80/98 |
| Fausses alertes (FP) | 5 | 20 |
| Fraudes manquées (FN) | 19 | 18 |

---

## Pourquoi l'Accuracy est trompeuse

```
Un modèle qui dit "tout est normal"
obtient Accuracy = 99.83%
mais détecte 0 fraude !

Métriques adaptées aux datasets déséquilibrés :
Recall    → combien de fraudes détectées ?
Precision → parmi mes alertes, combien sont vraies ?
F1-Score  → équilibre Precision / Recall
AUC-ROC   → capacité globale de discrimination
```

---

## Top features discriminantes

| Rang | Feature | Importance |
|---|---|---|
| 1 | V17 | 21.72% |
| 2 | V14 | 15.21% |
| 3 | V12 | 12.17% |
| 4 | V10 | 7.41% |
| 5 | V11 | 7.06% |

Les 3 premières features expliquent 49.1%
de la décision du modèle.

---

## Simulation sur nouvelles transactions

```
Transaction normale (23€) :
→ Proba fraude : 0.02%  → NORMALE ✅

Transaction frauduleuse (0.01€) :
→ Proba fraude : 99.95% → FRAUDE  ✅
```

---

## Leçons clés

**1 — Accuracy trompeuse sur dataset déséquilibré**
99.83% d'accuracy en disant "tout normal"
mais 0 fraude détectée.
Toujours utiliser Recall, Precision, F1, AUC-ROC.

**2 — class_weight='balanced' améliore le Recall**
+1 fraude détectée mais +15 fausses alertes.
Le choix dépend du coût métier.

**3 — Le montant ne suffit pas**
Une fraude de 0.01€ détectée grâce
aux features comportementales V17, V14, V12.

**4 — stratify=y indispensable**
Garantit le même ratio fraude/normale
dans train et test.

---

## Visualisations

### Déséquilibre des classes
![Desequilibre](outputs/01_desequilibre.png)

### Matrices de confusion et courbes ROC
![Evaluation](outputs/02_evaluation_modeles.png)

### Importance des features
![Features](outputs/03_importance_features.png)

---

## Stack technique

| Librairie | Usage |
|---|---|
| pandas | Manipulation des données |
| numpy | Calculs numériques |
| matplotlib / seaborn | Visualisations |
| scikit-learn | Random Forest, métriques, Pipeline |
| scipy | Tests statistiques |

---

## Lancer le projet

```bash
git clone https://github.com/Aous1997/credit-card-fraud-detection.git
cd credit-card-fraud-detection
pip install -r requirements.txt
jupyter notebook notebooks/fraud_detection.ipynb
```

---

## Structure

```
credit-card-fraud-detection/
├── data/
│   └── creditcard.csv
├── notebooks/
│   └── fraud_detection.ipynb
├── outputs/
│   ├── 01_desequilibre.png
│   ├── 02_evaluation_modeles.png
│   └── 03_importance_features.png
├── README.md
└── requirements.txt
```

---

## Statut du projet

- [x] Chargement et exploration
- [x] Analyse du déséquilibre
- [x] Normalisation Amount et Time
- [x] Split stratifié
- [x] Random Forest sans rééquilibrage
- [x] Random Forest avec class_weight balanced
- [x] Matrices de confusion
- [x] Courbes ROC et Precision-Recall
- [x] Importance des features
- [x] Simulation nouvelles transactions
- [ ] SMOTE — rééquilibrage synthétique
- [ ] Optimisation hyperparamètres
- [ ] XGBoost comparaison

---

## Auteur

Mouad AOUS — Ingenieur Qualite de l'Air | Data Analyst
LinkedIn : https://www.linkedin.com/in/mouad-aous/
Email : mouad.aous97@gmail.com