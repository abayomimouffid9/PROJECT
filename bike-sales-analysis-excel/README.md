# Bike Sales & Customer Analysis | Excel

[English](#english) · [Français](#français)

**Data Analytics Portfolio — Project 01**

### Dashboard preview / Aperçu du tableau de bord

![Bike Sales Dashboard](Dashboard.png)

[Download the Excel workbook / Télécharger le classeur Excel](Short%20Dashboard%20with%20Excel.xlsx)

**Additional screenshots / Captures complémentaires:** [Raw dataset](Capture%20d%27%C3%A9cran%20du%20dataset.png) · [Working sheet](Capture%20d%27%C3%A9cran%20du%20working_sheet.png) · [PivotTables](Capture%20d%27%C3%A9cran%20des%20TCD.png)

## English

### Overview
An end-to-end Excel analytics project exploring customer purchasing behaviour in a bicycle retail scenario. The objective is to transform raw data into actionable business insights through data preparation, exploratory analysis and dashboard design.

### Key metrics

| Customers | Buyers | Non-buyers | Purchase rate |
|---:|---:|---:|---:|
| 1,000 | 481 | 519 | 48.1% |

### Workbook structure

| Worksheet | Purpose |
|---|---|
| `bike_buyers` | Original dataset, preserved as a reference |
| `working_sheet` | Data cleaning, deduplication and transformations |
| `pivot_table` | PivotTable calculations and exploratory analysis |
| `Dashboard` | Charts, KPI cards and interactive slicers |

**Workflow:** Raw data → Data preparation → Analysis → Dashboard

### Approach

- **Data preparation:** removed 26 duplicate records (1,026 → 1,000), standardised categorical labels and preserved the original dataset.
- **Feature engineering:** created age brackets using nested IF functions (0–30, 31–54, 55+).
- **Analysis:** built four PivotTables to examine average income, age, purchase status and commute distance.
- **Reporting:** designed an Excel dashboard with three charts, four KPI cards and slicers for marital status, region and education.
- **Validation:** reconciled customer counts and purchase rate against the cleaned dataset.

### Key findings

| Segment | Buyers / Customers | Purchase rate |
|---|---:|---:|
| Age 31–54 | 383 / 701 | 54.6% |
| Age 55+ | 59 / 189 | 31.2% |
| Commute 2–5 miles | 95 / 162 | 58.6% |
| Commute over 10 miles | 33 / 111 | 29.7% |

The 31–54 age group represents the largest buyer segment. Customers commuting 2–5 miles show the highest observed purchase rate across commute groups. These findings support hypotheses for targeted marketing campaigns, subject to further testing.

**Tools:** Microsoft Excel · IF · COUNT · COUNTIF · PivotTables · PivotCharts · Slicers

**Scope:** Third-party practice dataset; descriptive analysis, not causal inference. Charts use slicers; KPI cards show overall totals. 

---

## Français

### Présentation
Projet d'analyse de données de bout en bout avec Excel, consacré au comportement d'achat de vélos. L'objectif est de transformer des données brutes en informations utiles à la décision grâce au nettoyage, à l'analyse exploratoire et à la conception d'un tableau de bord.

### Indicateurs clés

| Clients | Acheteurs | Non-acheteurs | Taux d'achat |
|---:|---:|---:|---:|
| 1 000 | 481 | 519 | 48,1 % |

### Structure du classeur

| Feuille | Rôle |
|---|---|
| `bike_buyers` | Conservation des données brutes |
| `working_sheet` | Nettoyage, suppression des doublons et transformations |
| `pivot_table` | Calculs par TCD et analyse exploratoire |
| `Dashboard` | Graphiques, cartes KPI et segments interactifs |

**Flux de traitement :** Données brutes → Préparation → Analyse → Tableau de bord

### Démarche

- **Préparation :** suppression de 26 doublons (1 026 → 1 000), harmonisation des libellés et conservation des données initiales.
- **Transformation :** création de tranches d'âge par fonctions SI imbriquées (0–30, 31–54, 55+).
- **Analyse :** construction de quatre TCD portant sur le revenu moyen, l'âge, le statut d'achat et la distance domicile-travail.
- **Reporting :** conception d'un dashboard avec trois graphiques, quatre cartes KPI et des segments sur le statut matrimonial, la région et le niveau d'études.
- **Validation :** contrôle des effectifs et du taux d'achat à partir des données nettoyées.

### Résultats clés

| Segment | Acheteurs / Clients | Taux d'achat |
|---|---:|---:|
| 31–54 ans | 383 / 701 | 54,6 % |
| 55 ans et plus | 59 / 189 | 31,2 % |
| Distance de 2 à 5 miles | 95 / 162 | 58,6 % |
| Distance supérieure à 10 miles | 33 / 111 | 29,7 % |

Les 31–54 ans constituent le principal groupe d'acheteurs. Les clients parcourant 2 à 5 miles présentent le taux d'achat le plus élevé parmi les groupes de distance. Ces constats permettent de définir des hypothèses de ciblage commercial à tester.

**Outils :** Microsoft Excel · SI · NB · NB.SI · TCD · Graphiques croisés dynamiques · Segments

**Périmètre :** jeu de données pédagogique tiers ; analyse descriptive, sans conclusion causale. Les graphiques sont filtrables par segments ; les cartes KPI affichent les totaux globaux. 
