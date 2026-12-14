# Cahier des charges
## Question :

À quelles clôtures hebdomadaires le gérant systématique du portefeuille S&P 500 doit-il activer une couverture pour éviter les baisses supérieures à 2,5 %, sans multiplier les couvertures inutiles ?

## 1. La décision:

À chaque clôture hebdomadaire (le vendredi à 16h00 heure de New York), le modèle estime la probabilité que l'indice S&P 500 subisse une baisse supérieure à 2,5 % au cours des 5 prochains jours de bourse.
- **Risque faible :** si la probabilité est inférieure au seuil défini, le portefeuille reste investi à 100 % sur le S&P 500.
- **Risque élevé :** si elle dépasse ce seuil, le gérant réduit son exposition à 50 % de `SPY` et place les 50 % restants en bons du Trésor américain à 3 mois (`DGS3MO`).

Le seuil sera calibré pour limiter les couvertures à environ 10 % des semaines, afin de trouver un équilibre entre protection du portefeuille et coûts de couverture.

## 2. La cible:

On définit une variable binaire :
- **Y = 1 :** le rendement cumulé de `SPY` sur les 5 prochains jours est inférieur ou égal à -2,5 %.
- **Y = 0 :** le rendement est supérieur à -2,5 %.
**Distribution :** Événement rare qui représente historiquement environ 6 % à 8 % des semaines sur la période 2007–2026.

## 3. La métrique:

La métrique principale sera la **PR-AUC**, qui permet d'évaluer la capacité du modèle à détecter les fortes baisses tout en limitant les fausses alertes.
Nous utiliserons aussi :
- **Rappel@Top-10% et Précision@Top-10% :** Mesurent la proportion des krachs interceptés si l'on s'impose un budget max de 10 % de semaines couvertes.
- **Ratio de Calmar et Drawdown Maximal nets de frais :** Vérifient en backtest que le gain au niveau du PR-AUC permet vraiment une réduction des pertes extrêmes après déduction des coûts de transaction.

L'objectif est de faire mieux qu'une stratégie simple basée sur le VIX, à la fois en prédiction et en performance financière.

## 4. Les garde-fous:

- **Look-ahead bias :** Utiliser uniquement les informations disponibles à la date de chaque prédiction.
- **Validation strictement chronologique :** Entraîner le modèle sur des données passées et le tester sur des périodes futures.
- **Prise en compte des coûts :** Intégrer les coûts de transaction (ex : 3bp sur ETF liquide) pour pénaliser les modèles instables ou trop dynamiques.
- **Explicabilité économique :** Utiliser les valeurs SHAP pour vérifier que les alertes s'appuient sur des mécanismes financiers interprétables (ex: inversion de la courbe de vol, tensions sur le crédit High Yield,...) et non sur du surapprentissage.

## 5. Les données:

**Périmètre temporel :** Données journalières de décembre 2007 à décembre 2026.

**Sources de data :**
  1. **CBOE :** Indices de vol implicite `VIX` (30j), `VIX9D` (9j, dès 2011), `VIX3M` (93j), `VVIX` (volatilité de la volatilité) et `SKEW`. Construction de la pente de structure par terme: `VIX3M - VIX` et `VIX3M / VIX9D` pour capter les inversions de courbe, de la prime de risque de volatilité: `VIX - Volatilité réalisée 21j` et les variations sur 5 jours.
  2. **FRED (Federal Reserve Economic Data) :** Spread de crédit High Yield américain (`BAMLH0A0HYM2`), pente des taux souverains US 10 ans – 2 ans (`T10Y2Y`) et taux sans risque 3 mois (`DGS3MO`). Construction des variations hebdomadaires et z-scores glissants sur 252 jours.
  3. **Yahoo Finance:** Historiques journaliers ajustés du S&P 500, `TLT` (obligations longues US) et `HYG` (ETF crédit High Yield). Construction des rendements passés (1j, 5j, 21j), volatilités réalisées (5j, 21j), drawdown courant depuis le plus haut glissant sur 63 jours, et corrélation glissante actions/obligations.

## 6. Le plan:

Approche progressive en partant d’un modèle simple vers un modèle plus complexe: 
- **Modèle naïf :** Règle déterministe et régression logistique basées uniquement sur le `VIX`: alerte déclenchée lorsque le `VIX` dépasse son 90e percentile glissant.
- **Modèle plus complexe :** utiliser LightGBM ou XGBoost pour combiner les indicateurs de volatilité, de crédit et de marché.

Extensions possibles : améliorer le modèle selon les résultats obtenus et étudier une stratégie de couverture par Put Spread.

### Jalons

- **Jalon 1:** Définir la problématique, rédiger le cahier des charges et présenter l'équipe.
- **Jalon 2:** Collecter et préparer les données, réaliser une première analyse exploratoire et construire le modèle naïf.
- **Jalon 3:** Créer les indicateurs financiers, entraîner le modèle avancé, interpréter les résultats.
- **Jalon 4:** Raffiner le modèle, essayer d'ajouter le Put Spread, synthétiser les résultats et préparer la soutenance.

### Décomposition des tâches 

- **Eva : Exploration de la data, visualisation et insights :** Analyse exploratoire des régimes de marché: EDA, visualisation des krachs historiques et de la structure par terme du VIX, reporting des indicateurs métier et synthèse des résultats.
- **Nolan : Feature engineering et validation temporelle :** Construction des indicateurs financiers (pente VIX, prime de risque de volatilité, z-scores crédit, corrélations) et mise en place de la validation.
- **Nathan : Architecture et modélisation :** Pipeline d'extraction, alignement temporel et entraînement/optimisation des modèles naïf et complexe.
- **Maximilien : Simulation financière explicabilité :** Ajout du put spread, moteur de backtest net de coûts de transaction et analyse SHAP pour faire le lien entre les résultats et le marché.

## Qui nous sommes:

### Le persona
**Entité incarnée :** Équipe Quantitative Investment Strategies (QIS) & Risk Overlay au sein d'une société de gestion d'actifs multi-actifs.
**Interlocuteur / client interne :** Le Chief Investment Officer (CIO) et le Comité des Risques, qui décident de l'intégration de l'indicateur dans le pilotage des mandats actions US.
**Signataire du cahier des charges :** Le responsable de la recherche quantitative représenté par l'équipe projet.

### Les vraies personnes
#### Eva:
* **Parcours :** DDEFI parcours Data.
* **Métier visé :** Data Analyst / Business Intelligence Analyst.
* **Pourquoi ce track :** Découvrir les marchés financiers et comprendre comment les données aident à anticiper les risques et à prendre des décisions.

#### Nolan:
* **Parcours :** DDEFI parcours Mathématiques Financières.
* **Métier visé :** Quant researcher ou analyst en finance de marché
* **Pourquoi ce track :** Aller plus loin que les maths pures et appliquer des méthodes statistiques sur des grands datasets de séries financières.

#### Nathan:
* **Parcours :** DDEFI parcours Mathématiques Financières.
* **Métier visé :** Trader en banque d’investissement.
* **Pourquoi ce track :** Concevoir des modèles prédictifs robustes face aux contraintes réelles.

#### Maximilien:
* **Parcours :** DDEFI parcours Corporate Finance.
* **Métier visé :** PE analyst
* **Pourquoi ce track :** Cours qui joint à la fois finance corpo et de marché, permet d’en apprendre plus sur l’écosystème global de la finance.
