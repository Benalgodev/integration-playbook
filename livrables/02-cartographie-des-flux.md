# 02 — Cartographie des flux

| Projet | Facturation électronique — raccordement à PA Horizon |
| --- | --- |
| Client | Valmont Distribution SAS (fictif) |
| Version | 1.0 — présentée au COPIL du 13 février 2026 |
| Date | 13 février 2026 |
| Rédaction | Chef de projet facturation électronique |
| Prérequis | [01 — Note de cadrage](01-note-de-cadrage.md) |

## 1. Objet

Ce document décrit, de bout en bout, les flux qui relient SAP S/4HANA, le middleware Valmont et PA Horizon. Il sert de référence commune à la DSI, à la comptabilité et aux équipes de PA Horizon pour les livrables suivants : mapping, recette, statuts et runbook.

Huit flux sont identifiés. Les volumes proviennent de la note de cadrage (40 000 factures émises, 28 000 reçues, 4 500 opérations d'e-reporting par an).

## 2. Vue d'ensemble

```mermaid
flowchart LR
    SAP["SAP S/4HANA<br/>SD · MM · FI"]
    MW["Middleware Valmont<br/>conversion, contrôles, supervision"]
    PA["PA Horizon<br/>plateforme agréée"]
    ANN["Annuaire central<br/>(via PA Horizon)"]
    OPE["Opérateur EDI<br/>(transitoire)"]
    CLI["Clients<br/>enseignes, grossistes"]
    FOU["Fournisseurs"]
    DGFIP["Administration fiscale"]

    SAP -- "F1 IDoc INVOIC02" --> MW
    MW -- "F1 UBL 2.1" --> PA
    MW -- "F2 EDIFACT D96A" --> OPE
    PA -- "factures" --> CLI
    FOU -- "factures" --> PA
    PA -- "F3 UBL / CII / Factur-X" --> MW
    MW -- "F3 IDoc entrant" --> SAP
    PA <-- "F4 F5 statuts CDAR" --> MW
    MW <-- "statuts" --> SAP
    MW -- "F6 F7 e-reporting" --> PA
    PA -- "données agrégées" --> DGFIP
    ANN -- "F8 adressage" --> PA
    PA -- "F8 export annuaire" --> MW
    MW -- "F8 mise à jour" --> SAP
```

## 3. Inventaire des flux

| Flux | Nom | Sens | Format | Volume annuel | Fréquence | Délai cible |
| --- | --- | --- | --- | --- | --- | --- |
| F1 | Émission B2B France | SAP → middleware → PA | IDoc INVOIC02 puis UBL 2.1 | 35 500 factures et avoirs | au fil de l'eau | < 15 min de SAP à PA |
| F2 | Copie EDIFACT enseignes | middleware → opérateur EDI | EDIFACT INVOIC D96A | 23 000 messages | au fil de l'eau | < 15 min |
| F3 | Réception fournisseurs | PA → middleware → SAP | UBL, CII, Factur-X | 28 000 factures | au fil de l'eau | < 30 min jusqu'à SAP |
| F4 | Statuts des factures émises | PA → middleware → SAP | CDAR | 35 500 factures × 3 statuts en moyenne | événementielle | < 10 min |
| F5 | Statuts des factures reçues | SAP → middleware → PA | CDAR | 28 000 factures × 2 statuts en moyenne | événementielle | < 1 h ouvrée |
| F6 | E-reporting des transactions | middleware → PA | flux de transaction | 4 500 opérations | quotidienne | J+1 avant 12 h |
| F7 | E-reporting des paiements | middleware → PA | flux de paiement | environ 400 opérations | hebdomadaire | selon la périodicité retenue |
| F8 | Annuaire et référentiels | PA → middleware → SAP | export annuaire | 1 200 clients, 450 fournisseurs | quotidienne, nuit | avant 6 h |

Les 35 500 factures du flux F1 se répartissent en 23 000 factures aux six enseignes et 12 500 aux grossistes. Les 6 000 avoirs sont inclus dans ces totaux. Les 4 500 opérations d'e-reporting regroupent 3 000 ventes à l'export et 1 500 ventes B2C, dont environ 400 prestations de service (livraison, installation) qui déclenchent le flux de paiement F7.

## 4. Détail des flux

### 4.1 F1 et F2 — Émission

```mermaid
sequenceDiagram
    autonumber
    participant SD as SAP SD
    participant MW as Middleware
    participant PA as PA Horizon
    participant EDI as Opérateur EDI
    SD->>MW: IDoc INVOIC02 enrichi (SIREN, adressage, catégories de TVA)
    MW->>MW: contrôle de structure et de complétude
    MW->>MW: totaux et TVA recalculés, comparés à SAP
    MW->>MW: conversion en UBL 2.1
    alt contrôle conforme
        MW->>PA: dépôt de la facture UBL
        PA-->>MW: accusé de dépôt (statut Déposée)
        MW-->>SD: mise à jour du statut dans la facture SAP
        opt client enseigne avec copie EDIFACT
            MW->>EDI: EDIFACT INVOIC D96A
        end
    else contrôle non conforme
        MW-->>SD: statut Erreur interne + motif
        MW->>MW: alerte file de reprise
    end
```

Règles de gestion :

- Un seul format de référence est émis vers PA Horizon : UBL 2.1. Le format EDIFACT n'est produit qu'en copie technique pour les enseignes qui ne sont pas encore migrées.
- Le middleware est le seul point de conversion. SAP ne produit ni UBL ni EDIFACT.
- L'IDoc n'est jamais rejoué tel quel : tout rejeu passe par la file de reprise, avec un identifiant d'idempotence (société, numéro de facture, exercice).
- Les avoirs suivent le même chemin que les factures, avec la référence de la facture d'origine.

Charge attendue : 35 500 factures par an représentent environ 140 par jour ouvré en moyenne, et jusqu'à 240 par jour ouvré en décembre (5 200 sur le mois, 22 jours ouvrés). La plus forte pointe attendue est de 60 factures par heure, en fin de journée de facturation.

### 4.2 F3 — Réception

```mermaid
sequenceDiagram
    autonumber
    participant F as Fournisseur
    participant PA as PA Horizon
    participant MW as Middleware
    participant MM as SAP MM / FI
    F->>PA: facture électronique
    PA->>PA: contrôles de conformité
    PA-->>F: statut Rejetée ou Déposée
    PA->>MW: facture + données structurées
    MW->>MW: rapprochement fournisseur et bon de commande
    alt rapprochement trouvé
        MW->>MM: IDoc entrant (facture logistique ou comptable)
        MM-->>MW: numéro de pièce SAP
        MW-->>PA: statut Prise en charge
    else rapprochement impossible
        MW->>MW: file de traitement manuel (comptabilité fournisseurs)
    end
```

Règles de gestion :

- Objectif : 85 % des 28 000 factures reçues intégrées sans ressaisie à M+3, soit environ 23 800 factures par an.
- Le rapprochement s'appuie sur le SIREN fournisseur, le numéro de bon de commande (BT-13) et le montant. En l'absence de bon de commande, la facture part en file manuelle.
- Les pièces jointes (PDF de lisibilité) sont archivées avec la facture structurée ; la donnée structurée fait foi.

### 4.3 F4 et F5 — Statuts

Les statuts transitent par le middleware, qui traduit les messages CDAR en statuts SAP et inversement. Le détail du cycle de vie fait l'objet du livrable 06. Pour la cartographie, retenir :

- Sens émission (F4) : PA Horizon informe Valmont du dépôt, de la mise à disposition, de la prise en charge, du rejet ou du refus par le client.
- Sens réception (F5) : Valmont informe PA Horizon de la prise en charge, du refus éventuel et du paiement.
- Un statut de rejet crée une alerte dans la supervision et une ligne dans la file de traitement des rejets (livrable 07).

### 4.4 F6 et F7 — E-reporting

```mermaid
flowchart TD
    A["SAP SD : ventes export et B2C"] --> B["Extraction quotidienne 22 h"]
    B --> C{"Type d'opération"}
    C -- "Export" --> D["Flux de transaction export<br/>3 000 par an"]
    C -- "B2C" --> E["Flux de transaction B2C<br/>1 500 par an, agrégé par jour"]
    C -- "Prestation de service B2C" --> F["Flux de paiement<br/>environ 400 par an"]
    D --> G["Contrôle de complétude<br/>nombre, montant HT, TVA"]
    E --> G
    F --> G
    G -- "conforme" --> H["Dépôt PA Horizon avant 12 h J+1"]
    G -- "écart" --> I["Alerte comptabilité clients"]
    H --> J["Accusé et suivi des anomalies"]
```

Règles de gestion :

- Les ventes B2C sont agrégées par jour, par taux de TVA et par catégorie d'opération : environ 250 lignes d'agrégat par an plutôt que 1 500 lignes unitaires.
- Les ventes à l'export (3 000 opérations) sont déclarées une par une, avec le pays de destination et le motif d'exonération.
- Le contrôle de complétude compare le nombre d'opérations et le total HT et TVA entre l'extraction SAP et le flux déposé. Tout écart supérieur à 0,01 € déclenche une alerte.

### 4.5 F8 — Annuaire et référentiels

- Chaque nuit, le middleware récupère l'adressage de PA Horizon pour les 1 200 clients et les 450 fournisseurs, et met à jour la table d'adressage dans SAP.
- SIREN et adresse de facturation électronique sont obligatoires dans SAP avant le 1er juin 2026 (gel des évolutions). Taux de fiabilisation visé : 100 % des clients d'enseigne, 98 % des grossistes.
- Un client sans adressage est facturé en mode dégradé (PDF et alerte) uniquement pendant la période d'hypercare.

## 5. Interfaces techniques

| Interface | Technologie | Authentification | Supervision |
| --- | --- | --- | --- |
| SAP → middleware | IDoc via tRFC, file d'entrée | compte technique dédié | monitoring IDoc (WE02) et alerte e-mail |
| Middleware → PA Horizon | API REST HTTPS | jeton OAuth 2.0, certificat client | tableau de bord de supervision |
| PA Horizon → middleware | API REST et notifications | jeton OAuth 2.0 | tableau de bord de supervision |
| Middleware → opérateur EDI | AS2 | certificat d'échange | accusé MDN |

## 6. Points de contrôle

| N° | Point de contrôle | Où | Bloquant |
| --- | --- | --- | --- |
| C1 | Structure de l'IDoc et champs obligatoires | middleware | oui |
| C2 | Cohérence des totaux et de la TVA avec SAP | middleware | oui |
| C3 | Conformité au schéma UBL et aux règles de gestion | middleware puis PA Horizon | oui |
| C4 | Adressage du destinataire connu dans l'annuaire | middleware | oui hors hypercare |
| C5 | Complétude de l'e-reporting | middleware | oui |
| C6 | Rapprochement fournisseur et commande | middleware | non, bascule en file manuelle |

## 7. Décisions et points ouverts

Décisions prises :

- Le middleware est l'unique point de conversion et de supervision ; aucun flux ne contourne le middleware.
- Les statuts sont synchronisés par événement, avec un rattrapage quotidien à 6 h pour les messages perdus.
- L'e-reporting B2C est agrégé par jour.

Points ouverts :

| Point | Responsable | Échéance |
| --- | --- | --- |
| Calendrier d'arrêt de la copie EDIFACT par enseigne | Responsable ventes grands comptes | 31 mars 2026 |
| Périodicité exacte du flux de paiement F7 | Comptabilité clients | 28 février 2026 |
| Dimensionnement du middleware pour la pointe de décembre | DSI | 15 mars 2026 |
