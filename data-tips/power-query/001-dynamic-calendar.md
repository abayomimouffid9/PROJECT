# TIP 001 — Dynamic Calendar Table | Power Query (M)

[English](#english) · [Français](#français) · [Back to tips / Retour aux fiches](../README.md)

## English

**Business use case:** Build a date dimension for sales reporting, monthly KPIs, quarterly comparisons and year-over-year analysis in Excel or Power BI.

**Principle:** Generate one row per day, from January 1 of the earliest order year to December 31 of the latest order year. The calendar adjusts when the source query is refreshed.

**How to reuse:**
1. In Power Query, create a blank query and open Advanced Editor.
2. Paste the M code below. Replace `Superstore-Sales Fact` and `Order Date` with the actual query and date column.
3. Rename the query `DimDate` and load it into the data model.
4. Create a one-to-many relationship from `DimDate[Date]` to the fact table's order date.

**Checks:** Source must contain at least one valid date; handle nulls and errors beforehand and ensure the date column is typed as Date. Confirm one unique row per day, no gaps and full-year coverage. Sort month labels by MonthNum; use MonthID for chronological multi-year grouping. In Power BI, configure the date table as appropriate for the model. The snippet uses the environment's default language for month and day names.

## Français

**Cas d'entreprise :** construire une dimension calendrier pour le reporting commercial, les KPI mensuels, les comparaisons trimestrielles et les analyses annuelles (YoY).

**Principe :** générer une ligne par jour, du 1er janvier de l'année de la première commande au 31 décembre de l'année de la dernière commande. Le calendrier s'adapte lors de l'actualisation de la requête source.

**Réutilisation :**
1. Créer une requête vide dans Power Query et ouvrir l'éditeur avancé.
2. Coller le code M ci-dessous et adapter `Superstore-Sales Fact` et `Order Date`.
3. Renommer la requête `DimDate` et la charger dans le modèle de données.
4. Créer une relation 1-à-N entre `DimDate[Date]` et la date de commande de la table de faits.

**Contrôles :** disposer d'au moins une date valide ; traiter les valeurs nulles et les erreurs en amont et typer la colonne en Date. Vérifier l'unicité des dates, la continuité et la couverture des années complètes. Trier MonthName par MonthNum et utiliser MonthID pour les regroupements chronologiques sur plusieurs années. Configurer la table de dates dans Power BI selon le modèle. Les noms des mois et des jours dépendent de la langue de l'environnement.

## Code — Power Query M

```powerquery
let    
    // Définition dynamique des bornes du calendrier
    StartDate = Date.StartOfYear(List.Min(#"Superstore-Sales Fact"[Order Date])),
    EndDate = Date.EndOfYear(List.Max(#"Superstore-Sales Fact"[Order Date])),

    // Génération de la liste des dates
    Source = {Number.From(StartDate)..Number.From(EndDate)},

    // Conversion en table
    #"Converted to Table" = Table.FromList(Source, Splitter.SplitByNothing(), null, null, ExtraValues.Error),
    #"Renamed Columns" = Table.RenameColumns(#"Converted to Table",{{"Column1", "Date"}}),
    #"Changed Type" = Table.TransformColumnTypes(#"Renamed Columns",{{"Date", type date}}),

    // Année
    #"Inserted Year" = Table.AddColumn(#"Changed Type", "Year", each Date.Year([Date]), Int64.Type),

    // Trimestre
    #"Inserted Quarter" = Table.AddColumn(#"Inserted Year", "Quarter", each Date.QuarterOfYear([Date]), Int64.Type),
    #"Added QuarterID" = Table.AddColumn(#"Inserted Quarter", "QuarterID", each Text.From([Year]) & "Q" & Text.From([Quarter]), type text),

    // Mois
    #"Inserted Month" = Table.AddColumn(#"Added QuarterID", "MonthNum", each Date.Month([Date]), Int64.Type),
    #"Added MonthID" = Table.AddColumn(#"Inserted Month", "MonthID", each Text.From([Year]) & Text.PadStart(Text.From([MonthNum]), 2, "0"), type text),
    #"Inserted MonthName" = Table.AddColumn(#"Added MonthID", "MonthName", each Text.Start(Date.MonthName([Date]), 3), type text),

    // Jour
    #"Inserted DayOfMonth" = Table.AddColumn(#"Inserted MonthName", "DayOfMonth", each Date.Day([Date]), Int64.Type),
    #"Inserted DayOfWeek" = Table.AddColumn(#"Inserted DayOfMonth", "DayofWeek", each Date.DayOfWeek([Date], Day.Monday), Int64.Type),
    #"Inserted DayName" = Table.AddColumn(#"Inserted DayOfWeek", "DayName", each Date.DayOfWeekName([Date]), type text)
in
    #"Inserted DayName"
```

## Expected output / Résultat attendu

| Date | Year | QuarterID | MonthID | MonthName | DayOfMonth | DayofWeek | DayName |
|---|---:|---|---|---|---:|---:|---|
| 2026-01-01 | 2026 | 2026Q1 | 202601 | Jan | 1 | 3 | Thursday |

Illustrative row with English locale; Monday = 0, Sunday = 6. The actual table also includes Quarter and MonthNum. / Exemple illustratif en anglais ; lundi = 0, dimanche = 6. La table comprend aussi Quarter et MonthNum.

**Status / Statut:** original learning snippet preserved; validate in the target data model before production use. / Code d'apprentissage conservé ; valider dans le modèle cible avant utilisation en production.
