# DistriNova — Rentabilité d'un parc de distributeurs automatiques

**Excel (Power Query, Power Pivot) · SQL Server (T-SQL) · Power BI (DAX)**
Données synthétiques réalistes : 43 machines, 26 clients B2B en Île-de-France, 2024-2025.

![Page Décision du dashboard](docs/img/05_decision.png)

## Le problème

DistriNova exploite 43 distributeurs automatiques (café, boissons fraîches, snacks, produits frais)
chez 26 clients B2B. Le CA progresse, mais personne ne sait quelles machines gagnent de l'argent
une fois tous les coûts imputés. La direction veut une décision machine par machine pour 2026.

## Recommandations

| Action | Machines | Gain estimé 2026 |
| --- | --- | --- |
| Remplacer les CoolBox 400 par des FrigoVend 500 | 6 | 6 280,50 € |
| Retirer les machines déficitaires à faible CA | 4 | 4 800,41 € |
| Revoir l'assortiment frais des machines Combo | 2 | 1 508,81 € |
| Renégocier la commission à 6 % | 2 | 344,69 € |
| **Total** | **14** | **12 934,41 €** |

Soit **+28,7 % de marge contributive** par rapport à 2025. 7 autres machines sont à surveiller, 20 à conserver.

Constats clés :
- **CA 2025 : 262 119 € (+10,3 %)** pour une marge contributive de 45 143 € (17,2 % du CA) ; **11 machines sur 43 perdent de l'argent**, presque toutes à faible CA.
- La hausse de 0,10 € des boissons chaudes a rapporté **+15 252 €** sans perte de volume (effet volume : −46 €) : la hausse a payé.
- Une CoolBox 400 coûte **2 077 € de maintenance par an**, près de trois fois une FrigoVend 500 (730 €), avec 41 pannes de froid en 2025 sur 6 machines et 59 h d'arrêt moyen.
- **6 pannes jamais déclarées** détectées (4 à 5 jours ouvrés sans vente ni ticket sur des machines à fort débit) : 583 € de CA perdu, d'où une alerte automatique recommandée.
- 17 produits sur 38 font 80 % du CA ; objectifs commerciaux atteints à 101,8 % pour l'équipe (Karim Benali 105,8 %, Julie Martin 99,5 %, Thomas Lefèvre 95,8 %).

## Architecture

![Modèle en étoile dans Power BI](docs/img/modele.png)

| Couche | Outil | Rôle |
| --- | --- | --- |
| Préparation | Excel / Power Query | Profilage, nettoyage des référentiels, journal d'anomalies |
| Bronze | SQL Server | Fichiers bruts chargés tels quels (texte) |
| Silver | SQL Server | Tables typées, dédoublonnées, corrigées |
| Gold | SQL Server | Modèle en étoile en vues, analyses, vue de décision |
| Restitution | Power BI | Modèle, mesures DAX, 5 pages orientées décision |

## Démarche

### 1. Excel / Power Query
- 8 sources profilées et **30 anomalies documentées** dans le [journal d'anomalies](docs/journal_anomalies.md) : doublons, libellés incohérents, dates et nombres dans plusieurs formats, prix d'achat manquant imputé par la médiane de sa catégorie.
- Fusions de requêtes, import d'un dossier de 24 fichiers mensuels, dépivotage, exploration de 497 728 transactions dans le modèle de données (Power Pivot).

### 2. SQL Server
- Architecture médaillon : bronze (fichiers bruts en texte), silver (tables typées et nettoyées), gold (modèle en étoile en vues).
- Entonnoir de la télémétrie : 497 728 lignes brutes, 494 760 après dédoublonnage, 494 638 sans la machine de test, 494 596 sans les horodatages de 1970 ; 283 produits reconstitués d'après le prix ; montants ×100 recalculés.
- 8 analyses dans [sql/05_analyses.sql](sql/05_analyses.sql) : CTE, LAG, DENSE_RANK, cumuls fenêtrés, CTE récursive, FULL OUTER JOIN pour l'effet prix/volume, « gaps and islands » pour les pannes silencieuses.
- Règles de décision dans [sql/06_decision.sql](sql/06_decision.sql) et 5 contrôles qualité relançables dans [sql/07_controles_qualite.sql](sql/07_controles_qualite.sql).

### 3. Power BI
- Modèle en étoile : 5 tables de faits, 4 dimensions, table de dates marquée.
- **38 mesures DAX** documentées dans [powerbi/mesures_dax.md](powerbi/mesures_dax.md) : N−1, cumul annuel, SUMX/RELATED, RANKX, Pareto ABC, règles de décision.
- 3 paramètres de simulation : coût d'un passage, seuil de retrait, taux de commission cible. À 25 € le passage, 3 machines de plus deviennent à retirer et le gain passe à 14 499 €.
- 5 pages orientées décision et une fiche machine par extraction. Chaque total est réconcilié au centime avec SQL.

| Synthèse | Machines | Maintenance |
| --- | --- | --- |
| ![Synthèse](docs/img/01_synthese.png) | ![Machines](docs/img/02_machines.png) | ![Maintenance](docs/img/04_maintenance.png) |

| Produits | Fiche machine (M043) |
| --- | --- |
| ![Produits](docs/img/03_produits.png) | ![Fiche machine](docs/img/06_fiche_machine.png) |

## Structure du repo

```
├── data/
│   ├── raw/            # 8 sources brutes (données synthétiques)
│   └── clean/          # 5 exports Excel nettoyés
├── excel/              # classeur de préparation Power Query
├── sql/                # 00-01 chargement bronze, 02-07 silver, gold, analyses, décision, contrôles
├── powerbi/            # rapport .pbix et documentation des mesures
└── docs/               # dictionnaire de données, journal d'anomalies, captures
```

## Reproduire le projet

1. Décompresser le repo dans `C:\distrinova`.
2. Exécuter `sql/00_bronze_creation_et_chargement_brut.sql` dans SSMS (SQL Server Express).
3. Exécuter `sql/01_bronze_chargement_exports_excel.sql`, puis les scripts `02` à `07` dans l'ordre.
4. Ouvrir `powerbi/distrinova.pbix` et actualiser (serveur `localhost\SQLEXPRESS`).

## Compétences mobilisées

Power Query (fusions, dépivotage, import de dossier, imputation) · Power Pivot ·
T-SQL (CTE, CTE récursive, ROW_NUMBER, LAG, DENSE_RANK, fenêtres cumulées, vues, contrôles qualité) ·
modélisation en étoile · DAX (time intelligence, RANKX, SUMX/RELATED, paramètres de simulation) ·
data storytelling.

---
Projet réalisé par **Sabri Kaci**, Data Analyst · [LinkedIn](https://www.linkedin.com/in/sabri-kaci-68a7561aa)
Données entièrement synthétiques, générées pour ce projet. Toute ressemblance avec une entreprise existante serait fortuite.
