# Mesures DAX

38 mesures, rangées dans la table `_Mesures` du rapport `distrinova.pbix`.
Valeurs de contrôle : année 2025, paramètres par défaut (18 € par passage, seuil de retrait 3 500 €, commission cible 6 %).
Chaque valeur est identique au centime au résultat SQL correspondant (`sql/05_analyses.sql`, `sql/06_decision.sql`).

| Mesure | Définition métier | Valeur de contrôle 2025 |
| --- | --- | --- |
| CA HT | Somme des montants nets, remboursements déduits | 262 119,10 € |
| Évolution CA % | (CA − CA N−1) ÷ CA N−1 | +10,28 % |
| Commission | Montant × taux de commission du site, vente par vente | 17 004,78 € |
| Coût réassort | Passages × coût par passage + périmés | 54 060,44 € |
| Maintenance | Coût HT des interventions | 25 888,08 € |
| Coût machine | Leasing ou amortissement mensuel des machines | 39 060,00 € |
| Marge contributive | CA − CMV − commission − réassort − maintenance − coût machine | 45 143,40 € |
| Taux de marge contributive | Marge contributive ÷ CA | 17,22 % |
| Machines actives | Machines au statut Active | 41 |
| Gain total | Somme des gains des actions recommandées | 12 934,41 € |

## Tables de support

```dax
-- Axe du graphique « gain par action » : les 6 actions possibles, dans l'ordre de priorité
Actions = DATATABLE("Action", STRING, "Ordre", INTEGER, {{"Remplacer", 1}, {"Retirer", 2}, {"Renégocier", 3}, {"Revoir l'assortiment", 4}, {"Surveiller", 5}, {"Conserver", 6}})

-- Axe du graphique en cascade : les lignes du compte de résultat, dans leur ordre comptable
Lignes P&L = DATATABLE("Ligne", STRING, "Ordre", INTEGER, {{"CA HT", 1}, {"CMV", 2}, {"Commission", 3}, {"Réassort", 4}, {"Maintenance", 5}, {"Coût machine", 6}})
```

Paramètres de simulation (Modélisation > Nouveau paramètre > Plage numérique) : Coût par passage (10 à 30, défaut 18), Seuil de retrait (1 000 à 6 000 par pas de 500, défaut 3 500), Taux cible (3 à 10 points, défaut 6).

## Ventes et temps

```dax
-- Chiffre d'affaires hors taxes des ventes visibles
CA HT = SUM(fact_ventes[montant_ht])

-- Coût d'achat des marchandises vendues
CMV = SUM(fact_ventes[cout_ht])

-- Nombre de transactions
Nb ventes = COUNTROWS(fact_ventes)

-- CA de la même période un an plus tôt
CA N-1 = CALCULATE([CA HT], SAMEPERIODLASTYEAR(dim_date[date_jour]))

-- Évolution du CA par rapport à l'année précédente (vide si pas d'année précédente)
Évolution CA % = DIVIDE([CA HT] - [CA N-1], [CA N-1])

-- CA cumulé depuis le 1er janvier
CA cumulé = TOTALYTD([CA HT], dim_date[date_jour])
```

## Coûts et marge

```dax
-- Commission reversée aux clients : chaque vente × le taux de commission de son site
Commission = SUMX(fact_ventes, fact_ventes[montant_ht] * RELATED(dim_machine[taux_commission]))

-- Nombre de passages de réassort
Nb passages = COUNTROWS(fact_visites)

-- Valeur HT des produits périmés jetés lors des passages
Périmés = SUM(fact_visites[valeur_perimes_ht])

-- Coût d'un passage lu sur le curseur, 18 € par défaut
Coût par passage choisi = SELECTEDVALUE('Coût par passage'[Coût par passage], 18)

-- Coût total du réassort : passages × coût d'un passage + périmés
Coût réassort = [Nb passages] * [Coût par passage choisi] + [Périmés]

-- Coût HT des interventions de maintenance
Maintenance = SUM(fact_interventions[cout_ht])

-- Coût mensuel des machines (leasing ou amortissement), par mois entamé
Coût machine = SUM(fact_couts_machine[cout_ht])

-- Ce que rapporte la machine une fois tous ses coûts directs déduits
Marge contributive = [CA HT] - [CMV] - [Commission] - [Coût réassort] - [Maintenance] - [Coût machine]

-- Marge contributive en pourcentage du CA
Taux de marge contributive = DIVIDE([Marge contributive], [CA HT])

-- Montant de la ligne du compte de résultat affichée, en négatif pour un coût (graphique en cascade)
Montant P&L =
SWITCH(
    SELECTEDVALUE('Lignes P&L'[Ligne]),
    "CA HT", [CA HT],
    "CMV", -[CMV],
    "Commission", -[Commission],
    "Réassort", -[Coût réassort],
    "Maintenance", -[Maintenance],
    "Coût machine", -[Coût machine]
)
```

## Produits, commerciaux et maintenance

```dax
-- Part du CA réalisée par ce produit et tous ceux qui vendent au moins autant (courbe de Pareto)
Part cumulée produit =
VAR ca_produit = [CA HT]
VAR ca_cumule =
    SUMX(
        FILTER(ALL(dim_produit), CALCULATE([CA HT]) >= ca_produit),
        CALCULATE([CA HT])
    )
RETURN
    IF(NOT ISBLANK(ca_produit), DIVIDE(ca_cumule, CALCULATE([CA HT], ALL(dim_produit))))

-- Classe ABC du produit : A jusqu'à 80 % du CA cumulé, B jusqu'à 95 %, C au-delà
Classe ABC =
VAR part = [Part cumulée produit]
RETURN
    IF(
        HASONEVALUE(dim_produit[id_produit]) && NOT ISBLANK(part),
        SWITCH(TRUE(), part <= 0.8, "A", part <= 0.95, "B", "C")
    )

-- Objectif de CA fixé aux commerciaux
Objectif CA = SUM(fact_objectifs[objectif_ca_ht])

-- CA réalisé rapporté à l'objectif
Atteinte objectif % = DIVIDE([CA HT], [Objectif CA])

-- Nombre de tickets de maintenance
Nb tickets = COUNTROWS(fact_interventions)

-- Nombre de pannes de réfrigération
Pannes froid = CALCULATE(COUNTROWS(fact_interventions), fact_interventions[type_panne] = "Réfrigération")

-- Machines présentes sur la période (comptées dans les coûts mensuels, reliés au calendrier)
Machines installées = DISTINCTCOUNT(fact_couts_machine[id_machine])

-- Coût de maintenance moyen par machine installée, pour comparer les modèles à parc égal
Maintenance par machine = DIVIDE([Maintenance], [Machines installées])

-- Durée moyenne d'arrêt d'une panne de réfrigération, en heures
Durée moyenne froid (h) = CALCULATE(AVERAGE(fact_interventions[duree_h]), fact_interventions[type_panne] = "Réfrigération")

-- CA perdu pendant les pannes jamais déclarées (toute la période, non filtré par l'année)
CA perdu = SUM(pannes_silencieuses[ca_perdu])
```

## Décision

```dax
-- CA des produits frais
CA frais = CALCULATE([CA HT], dim_produit[categorie] = "Frais")

-- Démarque des produits frais : périmés ÷ CA frais
Démarque frais % = DIVIDE([Périmés], [CA frais])

-- Seuil de CA sous lequel une machine déficitaire est retirée, lu sur le curseur
Seuil de retrait choisi = SELECTEDVALUE('Seuil de retrait'[Seuil de retrait], 3500)

-- Taux de commission visé en renégociation, lu sur le curseur (6 % par défaut)
Taux cible choisi = SELECTEDVALUE('Taux cible'[Taux cible], 6) / 100

-- Maintenance moyenne d'une FrigoVend 500, référence pour chiffrer un remplacement
Maintenance FrigoVend =
CALCULATE(
    DIVIDE([Maintenance], DISTINCTCOUNT(dim_machine[id_machine])),
    REMOVEFILTERS(dim_machine),
    dim_machine[modele] = "FrigoVend 500"
)

-- Nombre de machines en service
Machines actives = CALCULATE(COUNTROWS(dim_machine), dim_machine[statut] = "Active")

-- Classement de la machine par marge contributive parmi tout le parc (1 = la plus rentable) ;
-- ALL(dim_machine) et non ALL(id_machine), sinon le classement se fait par client ou par modèle dès que ces colonnes sont dans le tableau
Rang machine =
IF(
    HASONEVALUE(dim_machine[id_machine]),
    RANKX(ALL(dim_machine), [Marge contributive], , DESC)
)

-- Action recommandée pour une machine active : la première règle vérifiée l'emporte
Action recommandée =
VAR ca = [CA HT]
VAR marge = [Marge contributive]
VAR taux = SELECTEDVALUE(dim_machine[taux_commission])
RETURN
IF(
    HASONEVALUE(dim_machine[id_machine]) && SELECTEDVALUE(dim_machine[statut]) = "Active",
    SWITCH(
        TRUE(),
        [Pannes froid] >= 4, "Remplacer",
        marge < 0 && ca < [Seuil de retrait choisi], "Retirer",
        taux >= 0.10 && marge < 0.15 * ca, "Renégocier",
        SELECTEDVALUE(dim_machine[type_machine]) = "Combo" && [Démarque frais %] > 0.15, "Revoir l'assortiment",
        marge < 0.10 * ca, "Surveiller",
        "Conserver"
    )
)

-- Gain annuel attendu de l'action recommandée
Gain estimé =
VAR action = [Action recommandée]
RETURN
SWITCH(
    action,
    "Remplacer", [Maintenance] - [Maintenance FrigoVend] - 300,
    "Retirer", -[Marge contributive],
    "Renégocier", [CA HT] * (SELECTEDVALUE(dim_machine[taux_commission]) - [Taux cible choisi]),
    "Revoir l'assortiment", 0.6 * [Périmés],
    IF(ISBLANK(action), BLANK(), 0)
)

-- Somme des gains, évalués machine par machine
Gain total = SUMX(VALUES(dim_machine[id_machine]), [Gain estimé])

-- Nombre de machines concernées par l'action affichée (toutes les actives sur la ligne de total)
Machines par action =
VAR action_choisie = SELECTEDVALUE(Actions[Action])
RETURN
COUNTROWS(
    FILTER(
        VALUES(dim_machine[id_machine]),
        IF(ISBLANK(action_choisie), NOT ISBLANK([Action recommandée]), [Action recommandée] = action_choisie)
    )
)

-- Gain total de l'action affichée
Gain par action =
VAR action_choisie = SELECTEDVALUE(Actions[Action])
RETURN
SUMX(
    FILTER(
        VALUES(dim_machine[id_machine]),
        IF(ISBLANK(action_choisie), NOT ISBLANK([Action recommandée]), [Action recommandée] = action_choisie)
    ),
    [Gain estimé]
)
```
