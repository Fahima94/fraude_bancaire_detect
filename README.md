# 💶 Détection automatique de faux billets

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-4051B5?style=flat-square)
![Faux détectés](https://img.shields.io/badge/Faux_d%C3%A9tect%C3%A9s_(test)-98%2F100-success?style=flat-square)

> **En une phrase :** un algorithme qui dit si un billet en euros est vrai ou faux à partir de 6 mesures géométriques. Sur 300 billets jamais vus, il détecte **98 contrefaçons sur 100** et ne signale à tort qu'**1 vrai billet sur 200**.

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
2. **Valeurs manquantes** : imputation de `margin_low` par **régression linéaire** sur les 5 autres mesures (sélection backward, vérification des hypothèses). La variable cible `is_genuine` n'est **pas** utilisée : elle n'existe pas en production.
3. **ACP** sur les mesures standardisées, sans la cible, pour visualiser la séparation des deux classes.
4. **Protocole sans fuite de données** : découpage 80/20 stratifié sur les données brutes, puis imputation, standardisation et modèle dans un même `Pipeline` ajusté sur l'entraînement seul. Hyperparamètres choisis par validation croisée à 5 plis.
5. **Trois modèles mis en concurrence**, évalués sur le même jeu de test (100 faux, 200 vrais). La classe d'intérêt est le **faux billet** :

| Modèle | Type | Accuracy CV | Faux détectés (test) | Fausses alertes (test) | AUC |
|---|---|---|---|---|---|
| K-means (centroïdes) | Non supervisé | – | 95/100 | 1/200 | – |
| **Régression logistique** ✅ | Supervisé | 99,2 % | **98/100** | **1/200** | 0,9995 |
| KNN (k = 11) | Supervisé | 99,2 % | 98/100 | 1/200 | 0,9994 |

À performance égale, la **régression logistique** est retenue : interprétable (longueur et marge basse sont décisives), légère, avec des probabilités exploitables pour régler un seuil d'alerte. Une validation croisée répétée (10 × 5 plis) confirme l'ordre de grandeur : **≈ 98 % des faux détectés, ≈ 0,4 % de fausses alertes**.

<p align="center"><img src="images/matrice_confusion_test.png" width="380" alt="Matrice de confusion sur le jeu de test : 98 faux détectés, 2 manqués, 1 fausse alerte, 199 vrais reconnus"></p>

6. **Déploiement** : fonction `detection_faux_billets()` qui charge le pipeline sauvegardé (`joblib`), lit un CSV de production et renvoie l'authenticité et la probabilité pour chaque billet. L'imputation et la standardisation apprises à l'entraînement sont réutilisées telles quelles.

> **Corrections de décembre 2026.** La première version affichait 99 % pour le KNN : la cellule réutilisait en fait la régression logistique, l'imputation et l'ACP utilisaient la variable cible, le rappel était calculé sur les vrais billets et l'AUC sur des prédictions 0/1. Les chiffres ci-dessus sont recalculés après correction.

## 📁 Contenu du dépôt

```
data/billets.csv                    → jeu d'entraînement (1 500 billets)
notebooks/faux_billets_v1.ipynb     → première itération (archivée)
notebooks/faux_billets_v2.ipynb     → version finale corrigée (modèles + déploiement)
models/My_function.ipynb            → bibliothèque de fonctions d'exploration et de modélisation
images/matrice_confusion_test.png   → matrice de confusion du modèle retenu
```

Pour réexécuter : ouvrir `notebooks/faux_billets_v2.ipynb` depuis le dossier `notebooks/` (les modèles sont enregistrés dans `models/`, non versionnés).

## 💡 Ce que ce projet montre

- Traduire un besoin d'organisme public en problème de classification
- Comparer des approches supervisées et non supervisées avec des métriques adaptées au risque (un faux billet non détecté coûte plus qu'une fausse alerte)
- Livrer un **outil utilisable**, pas seulement un notebook

---

<div align="center">

**Fahima Behillil** · Cheffe de projet IA & Automatisation · *Business Tech Bridge*

[LinkedIn](https://www.linkedin.com/in/fahima-be/) · [Prendre RDV (Horizons Datas)](https://calendly.com/horizonsdatas/30min) · [Tous mes projets](https://github.com/Fahima94)

</div>
