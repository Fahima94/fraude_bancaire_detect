# 💶 Détection automatique de faux billets

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-4051B5?style=flat-square)
![Accuracy](https://img.shields.io/badge/Accuracy_test-99%25-success?style=flat-square)

> **En une phrase :** un algorithme qui dit si un billet en euros est vrai ou faux à partir de 6 mesures géométriques, avec **99 % d'accuracy** sur le jeu de test.

📄 [Voir la présentation des livrables](https://drive.google.com/file/d/1KYB6l2zBXlWT78EWSbzuhMhLlnIyg56r/view?usp=drive_link)

---

## 🎯 Le problème métier

L'**ONCFM** (Organisation nationale de lutte contre le faux-monnayage) veut identifier automatiquement les contrefaçons.
Les machines de contrôle mesurent chaque billet ; les écarts entre vrais et faux sont invisibles à l'œil nu, mais pas pour un modèle.

**Délai : 1 mois** pour livrer un algorithme exploitable sur un fichier de production.

## 📦 Les données

1 500 billets étiquetés (1 000 vrais, 500 faux), 6 variables en millimètres :

| Variable | Description |
|---|---|
| `length` | Longueur |
| `height_left` / `height_right` | Hauteur mesurée à gauche / à droite |
| `margin_up` / `margin_low` | Marge haute / basse entre le bord et l'image |
| `diagonal` | Diagonale |

## 🧪 Démarche

1. **Exploration** : distributions et corrélations. Les faux billets sont plus hauts et ont des marges basses plus grandes.
2. **Valeurs manquantes** : imputation de `margin_low` par **régression linéaire** (sélection backward, vérification des hypothèses : normalité, homoscédasticité, multicolinéarité).
3. **ACP** pour visualiser la séparation des deux classes.
4. **Trois modèles mis en concurrence** :

| Modèle | Type | Accuracy (test) | Précision | Rappel |
|---|---|---|---|---|
| K-means (centroïdes) | Non supervisé | 0,98 | 0,98 | 0,97 |
| Régression logistique | Supervisé | 0,96 | 0,97 | 0,96 |
| **KNN** ✅ | Supervisé | **0,99** | **0,99** | **1,00** |

5. **Évaluation** par matrice de confusion : sur 1 200 billets d'entraînement, seulement **5 faux positifs et 4 faux négatifs**.
6. **Déploiement** : fonction `detection_faux_billets()` qui charge le modèle sauvegardé (`joblib`), lit un CSV de production et renvoie l'authenticité et la probabilité pour chaque billet.

## 📁 Contenu du dépôt

```
data/billets.csv                      → jeu d'entraînement
notebooks/fraude_bancaire_v1.ipynb    → première itération
notebooks/fraude_bancaire_v2.ipynb    → version finale (modèles + déploiement)
models/My_function.ipynb              → fonction de prédiction
```

## 💡 Ce que ce projet montre

- Traduire un besoin d'organisme public en problème de classification
- Comparer des approches supervisées et non supervisées avec des métriques adaptées au risque (un faux billet non détecté coûte plus qu'une fausse alerte)
- Livrer un **outil utilisable**, pas seulement un notebook

---

<div align="center">

**Fahima Behillil** · Cheffe de projet IA & Automatisation · *Business Tech Bridge*

[LinkedIn](https://www.linkedin.com/in/fahima-be/) · [Prendre RDV (Horizons Datas)](https://calendly.com/horizonsdatas/30min) · [Tous mes projets](https://github.com/Fahima94)

</div>
