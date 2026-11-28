# Bike Sales & Customer Analysis — Excel

[English](#english) | [Français](#français)

**Project 01 · Data Analytics Portfolio · Microsoft Excel · Guided learning project**

## English

### 1. Project overview

This personal learning project explores what Microsoft Excel can achieve in an end-to-end data analytics workflow, from raw customer data to an interactive dashboard. The goal is to practise data preparation, business analysis, reporting and data visualisation in a realistic bicycle retail scenario.

The business question is: **Which customer characteristics are associated with bicycle purchases?**

### 2. Dataset

The source is the Bike Buyers dataset used in Alex The Analyst's Excel portfolio tutorial. The analysis covers 1,000 customer records after cleaning, with a binary purchase outcome (Yes/No).

| Fields | Description |
|---|---|
| ID | Customer identifier |
| Marital Status, Gender, Age, Children | Demographic information |
| Income, Education, Occupation | Socioeconomic information |
| Home Owner, Cars | Household characteristics |
| Commute Distance, Region | Mobility and geography |
| Purchased Bike | Purchase status (Yes/No) |
| Age Brackets | Derived age category |

Income amounts are treated as euros for this exercise.

### 3. Work performed

1. Preserved the raw dataset in the `bike_buyers` worksheet and created a working sheet for data preparation.
2. Removed duplicate records and standardised categorical labels.
3. Created a derived Age Brackets column using nested IF functions to group customers into Young Adult (0–30), Middle Age (31–54) and Senior (55+).
4. Built PivotTables to calculate average income by gender and purchase status, customer counts by age bracket, and customer counts by commute distance. An additional age-level PivotTable was also explored.
5. Created column and line charts and assembled them into a dashboard.
6. Added slicers for marital status, region and education to support exploratory filtering.
7. Created four KPI cards for total customers, buyers, non-buyers and purchase rate.
8. Improved chart titles, formatting and dashboard readability.

Age segmentation formula (English Excel):

```excel
=IF(L2>=55,"Senior (55+)",IF(L2>=31,"Middle Age (31-54)","Young Adult (0-30)"))
```

### 4. Key performance indicators

| KPI | Calculation | Result |
|---|---|---:|
| Total Customers | Count of cleaned customer IDs | 1,000 |
| Bike Buyers | Count of Purchased Bike = Yes | 481 |
| Non-Buyers | Count of Purchased Bike = No | 519 |
| Purchase Rate | Buyers / Total Customers | 48.1% |

### 5. Business insights

| Customer age group | Buyers | Total | Purchase rate |
|---|---:|---:|---:|
| Young Adult (0–30) | 39 | 110 | 35.5% |
| Middle Age (31–54) | 383 | 701 | 54.6% |
| Senior (55+) | 59 | 189 | 31.2% |

| Commute distance | Buyers | Total | Purchase rate |
|---|---:|---:|---:|
| 0–1 miles | 200 | 366 | 54.6% |
| 1–2 miles | 77 | 169 | 45.6% |
| 2–5 miles | 95 | 162 | 58.6% |
| 5–10 miles | 76 | 192 | 39.6% |
| More than 10 miles | 33 | 111 | 29.7% |

- Customers aged 31–54 have the highest observed purchase rate among the three age groups and represent the largest number of buyers.
- Customers commuting 2–5 miles have the highest observed purchase rate among commute groups. The 0–1 mile group contains the largest number of buyers.
- Average income is higher among buyers than non-buyers in both gender categories in this sample.

These are descriptive associations, not causal findings. Marketing teams could test targeted campaigns for the strongest segments and assess campaign performance before expanding them.

### 6. Skills practised

Data cleaning · Deduplication · Conditional formulas · Customer segmentation · PivotTables · PivotCharts · Slicers · KPI calculation · Dashboard design · Business interpretation

### 7. Limitations and next steps

This is a tutorial-based practice project, not a production deployment. The dataset does not establish purchase dates, prices or revenue; purchase rates are calculated per customer, not per transaction. Dashboard filtering of KPI cards has not yet been independently verified. Potential improvements include filter-aware KPIs, purchase-rate charts by segment and an automated Power Query workflow.

### 8. Source and reproducibility

Learning reference: [Alex The Analyst — YouTube channel](https://www.youtube.com/@AlexTheAnalyst). This portfolio entry documents my own practice and dashboard based on a guided Excel project. The workbook and raw dataset are not redistributed here pending permission and a final file review.

---

## Français

### 1. Présentation du projet

Ce projet personnel d'apprentissage vise à explorer les possibilités de Microsoft Excel dans un processus complet de Data Analytics, depuis les données brutes jusqu'au tableau de bord interactif. Il permet de mettre en pratique la préparation des données, l'analyse métier, le reporting et la visualisation à travers un cas de vente de vélos.

La problématique est : **quelles caractéristiques des clients sont associées à l'achat d'un vélo ?**

### 2. Jeu de données

Le jeu Bike Buyers provient du projet Excel guidé d'Alex The Analyst. Après nettoyage, l'analyse porte sur 1 000 clients et leur statut d'achat (Yes/No).

| Champs | Description |
|---|---|
| ID | Identifiant du client |
| Marital Status, Gender, Age, Children | Données démographiques |
| Income, Education, Occupation | Données socioéconomiques |
| Home Owner, Cars | Caractéristiques du foyer |
| Commute Distance, Region | Mobilité et géographie |
| Purchased Bike | Statut d'achat |
| Age Brackets | Tranche d'âge calculée |

Les montants des revenus sont considérés en euros dans le cadre de cet exercice.

### 3. Travaux réalisés

1. Conservation des données brutes dans la feuille `bike_buyers` et création d'une feuille de travail.
2. Suppression des doublons et harmonisation des libellés catégoriels.
3. Création d'une colonne Age Brackets avec des fonctions SI imbriquées : jeunes adultes (0–30 ans), adultes (31–54 ans) et seniors (55 ans et plus).
4. Création de tableaux croisés dynamiques pour analyser le revenu moyen selon le genre et le statut d'achat, les effectifs par tranche d'âge et par distance domicile-travail. Exploration complémentaire des effectifs par âge.
5. Création des graphiques en colonnes et en courbes et assemblage du tableau de bord.
6. Ajout de segments de filtrage pour le statut matrimonial, la région et le niveau d'études.
7. Création de quatre cartes KPI : nombre total de clients, acheteurs, non-acheteurs et taux d'achat.
8. Amélioration des titres, de la mise en forme et de la lisibilité du tableau de bord.

Formule de segmentation des âges (Excel français) :

```excel
=SI(L2>=55;"Senior (55+)";SI(L2>=31;"Middle Age (31-54)";"Young Adult (0-30)"))
```

### 4. Indicateurs clés

| KPI | Calcul | Résultat |
|---|---|---:|
| Nombre total de clients | Comptage des ID après nettoyage | 1 000 |
| Acheteurs | Comptage de Purchased Bike = Yes | 481 |
| Non-acheteurs | Comptage de Purchased Bike = No | 519 |
| Taux d'achat | Acheteurs / Total clients | 48,1 % |

### 5. Résultats et recommandations

| Tranche d'âge | Acheteurs | Total | Taux d'achat |
|---|---:|---:|---:|
| Jeunes adultes (0–30) | 39 | 110 | 35,5 % |
| Adultes (31–54) | 383 | 701 | 54,6 % |
| Seniors (55+) | 59 | 189 | 31,2 % |

| Distance domicile-travail | Acheteurs | Total | Taux d'achat |
|---|---:|---:|---:|
| 0–1 mile | 200 | 366 | 54,6 % |
| 1–2 miles | 77 | 169 | 45,6 % |
| 2–5 miles | 95 | 162 | 58,6 % |
| 5–10 miles | 76 | 192 | 39,6 % |
| Plus de 10 miles | 33 | 111 | 29,7 % |

- Les clients de 31 à 54 ans présentent le taux d'achat le plus élevé parmi les tranches d'âge et le plus grand nombre d'acheteurs.
- Les clients parcourant 2 à 5 miles présentent le taux d'achat le plus élevé parmi les groupes de distance. Le groupe de 0 à 1 mile contient le plus d'acheteurs.
- Le revenu moyen des acheteurs est supérieur à celui des non-acheteurs pour les deux catégories de genre dans cet échantillon.

Ces résultats décrivent des associations, sans établir de causalité. Ils peuvent servir à définir des hypothèses de ciblage commercial à tester.

### 6. Compétences mises en pratique

Nettoyage des données · Suppression des doublons · Formules conditionnelles · Segmentation · TCD · Graphiques croisés dynamiques · Segments · KPI · Conception de dashboards · Analyse métier

### 7. Limites et améliorations possibles

Il s'agit d'un projet pédagogique guidé, et non d'une solution déployée en entreprise. Les données ne permettent pas de mesurer le chiffre d'affaires, ni les évolutions temporelles des ventes. Le taux d'achat est calculé par client. La réaction des cartes KPI aux segments reste à vérifier indépendamment. Les améliorations envisageables incluent des KPI réactifs aux filtres, des graphiques de taux d'achat par segment et l'automatisation avec Power Query.

### 8. Source et reproductibilité

Référence pédagogique : [Alex The Analyst — chaîne YouTube](https://www.youtube.com/@AlexTheAnalyst). Ce projet documente ma mise en pratique personnelle d'un tutoriel Excel. Le classeur et les données brutes ne sont pas redistribués ici, dans l'attente de la vérification des droits et du fichier final.
