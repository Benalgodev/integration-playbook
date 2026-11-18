# 01 — Note de cadrage

| Projet | Facturation électronique — raccordement à PA Horizon |
| --- | --- |
| Client | Valmont Distribution SAS (fictif) |
| Version | 1.0 — validée en COPIL de cadrage |
| Date | 23 janvier 2026 |
| Rédaction | Chef de projet facturation électronique |
| Validation | Directeur administratif et financier, DSI |

## 1. Contexte

Valmont Distribution est une ETI de négoce d'épicerie sèche et de produits d'hygiène : 320 M€ de chiffre d'affaires, 780 salariés, deux entrepôts. Ses clients sont six enseignes de la grande distribution, environ 1 200 grossistes et professionnels de la restauration, et quelques clients export.

La facturation est produite dans **SAP S/4HANA** (module SD pour les ventes, MM et FI pour les achats). Les factures aux enseignes partent aujourd'hui en **EDIFACT INVOIC D96A** via un opérateur EDI ; les autres clients reçoivent un PDF par mail ou un courrier.

En tant qu'ETI, Valmont est soumise à la réforme dès le **1er septembre 2026** : réception et émission de factures électroniques, e-reporting et transmission des statuts. La direction a retenu une plateforme agréée unique, **PA Horizon**, pour l'ensemble des flux.

## 2. Périmètre

### Dans le périmètre

| Lot | Contenu |
| --- | --- |
| L1 — Émission | Factures et avoirs B2B France générés par SAP SD, transmis à PA Horizon au format UBL 2.1 conforme EN 16931 |
| L2 — Réception | Factures fournisseurs reçues de PA Horizon, intégrées dans SAP (MM/FI) |
| L3 — E-reporting | Données de transaction (export, B2C) et données de paiement transmises via PA Horizon |
| L4 — Statuts | Cycle de vie des factures émises et reçues, statuts obligatoires remontés dans SAP |
| L5 — Annuaire et référentiels | SIREN et adressage clients et fournisseurs fiabilisés dans SAP, cohérents avec l'annuaire |
| L6 — Accompagnement | Formation, communication aux enseignes et aux fournisseurs, procédures |

### Hors périmètre

- Les messages EDI hors facture (ORDERS, DESADV, RECADV) : inchangés.
- Le rapprochement automatique commande / réception / facture : prévu dans un lot 2 en 2027.
- L'archivage : le système d'archivage actuel est conservé, seul son alimentation évolue.
- Les factures au secteur public : Valmont n'en émet pas.

## 3. Volumes

### Émission (base 2025)

| Flux | Factures / an | Part | Traitement cible |
| --- | ---: | ---: | --- |
| Enseignes grande distribution (EDIFACT) | 23 000 | 57,5 % | Facture électronique via PA Horizon |
| Grossistes et restauration (PDF, papier) | 12 500 | 31,3 % | Facture électronique via PA Horizon |
| Export UE et hors UE | 3 000 | 7,5 % | E-reporting |
| B2C (ventes au personnel, boutique) | 1 500 | 3,7 % | E-reporting |
| **Total** | **40 000** | **100 %** | |

- Dont **6 000 avoirs** (15 %), principalement des remises et litiges avec les enseignes.
- Moyenne de **3 330 factures par mois**, pic à **5 200 en décembre**.
- **35 500 factures** entrent dans le périmètre facture électronique, **4 500** dans le e-reporting.

### Réception

- **28 000 factures fournisseurs par an**, émises par **450 fournisseurs actifs**.
- Aujourd'hui, 35 % arrivent en PDF par mail et 65 % sur papier ; saisie manuelle par 4 comptables fournisseurs.

### Volume de documents facturé par PA Horizon

Environ **68 000 documents par an** : 35 500 factures émises, 28 000 reçues et 4 500 transactions e-reporting, hors statuts.

## 4. Objectifs

| Objectif | Indicateur | Cible |
| --- | --- | --- |
| Conformité émission | Part des factures B2B France émises via PA Horizon | 100 % au 1er septembre 2026 |
| Qualité des données | Taux de rejet à la plateforme | < 1,5 % à M+1, < 0,5 % à M+3 |
| Conformité réception | Factures fournisseurs reçues via PA et intégrées dans SAP | 100 % |
| Productivité réception | Factures intégrées sans ressaisie | ≥ 85 % à M+3 |
| Conformité e-reporting | Transmissions dans les délais | 100 % |
| Suivi | Statuts obligatoires visibles dans SAP | Sous 24 h |
| Délai d'émission | Validation SAP → dépôt sur PA Horizon | < 2 h |
| Trésorerie | DSO | Non dégradé, ≤ 52 jours |
| Coût | Coût de traitement d'une facture émise | De 4,10 € à 1,60 € |

## 5. Choix structurants

1. **Une seule plateforme** : PA Horizon pour l'émission, la réception et le e-reporting.
2. **Un seul format émis : UBL 2.1** conforme EN 16931. La conversion SAP → UBL est réalisée dans le middleware de Valmont, pour garder la maîtrise du mapping (livrable 03).
3. **Point de sortie SAP : IDoc INVOIC02**, déjà utilisé pour l'EDI actuel, enrichi des données manquantes (SIREN, adressage, catégories de TVA).
4. **Réception** : PA Horizon livre de l'UBL ou du CII ; le middleware alimente SAP via le flux d'intégration des factures entrantes.
5. **Statuts** : les statuts reçus de PA Horizon sont stockés dans SAP et pilotent les relances et litiges (livrable 06).

## 6. Budget

### Projet (build 2026)

| Poste | Hypothèse | Montant |
| --- | --- | ---: |
| PA Horizon — mise en service | Forfait | 25 k€ |
| Intégrateur SAP et middleware | 180 jours × 850 € | 153 k€ |
| Licences middleware | Extension annuelle | 30 k€ |
| Équipe interne | 260 jours × 550 € (valorisation) | 143 k€ |
| Recette et accompagnement | Formation 40 personnes, campagne fournisseurs | 35 k€ |
| Provision pour aléas | 10 % | 39 k€ |
| **Total build** | | **425 k€** |

### Récurrent (run annuel)

| Poste | Montant |
| --- | ---: |
| Abonnement PA Horizon | 36 k€ |
| Volumétrie : 68 000 documents × 0,18 € | 12 k€ |
| Maintenance des interfaces | 24 k€ |
| **Total run** | **72 k€ / an** |

### Gains attendus

- Émission : 40 000 factures × (4,10 € − 1,60 €) = **100 k€ par an** (impression, affranchissement, traitement).
- Réception : 2 ETP de saisie redéployés sur le contrôle et les litiges, soit **90 k€ par an**.
- Gain net après run : **118 k€ par an**, retour sur investissement en **3 ans et 7 mois**.

## 7. Jalons

| Date | Jalon |
| --- | --- |
| 12 janvier 2026 | Lancement |
| 23 janvier 2026 | COPIL de cadrage — validation de cette note |
| 27 février 2026 | Cartographie des flux et spec de mapping validées |
| 31 mars 2026 | Raccordement à l'environnement de qualification de PA Horizon |
| 30 avril 2026 | Fin des développements SAP et middleware |
| 5 mai – 26 juin 2026 | Recette : intégration, bout en bout, enseignes |
| 3 juillet 2026 | Go / No-Go du pilote |
| 15 juillet – 14 août 2026 | Pilote : 2 enseignes, 30 fournisseurs |
| 21 août 2026 | Go / No-Go de la bascule |
| **1er septembre 2026** | **Mise en production réglementaire** |
| 1er septembre – 30 octobre 2026 | Hypercare |
| 20 novembre 2026 | Bilan et clôture |

## 8. Hypothèses

- PA Horizon est immatriculée et son environnement de qualification est disponible au plus tard le 15 mars 2026.
- Les six enseignes sont raccordées à leur propre plateforme agréée au 1er septembre 2026.
- Le calendrier réglementaire n'est pas modifié.
- Le SIREN est renseigné pour 82 % des clients dans SAP aujourd'hui ; il le sera à 100 % au 30 juin 2026.
- L'équipe IT met à disposition 3 ETP de janvier à octobre.
- Les évolutions SAP hors projet sont gelées du 1er juin au 30 septembre 2026.
- Le flux EDIFACT vers les enseignes peut être maintenu comme copie technique pendant la transition ; la facture de référence est celle transmise via PA Horizon. À confirmer enseigne par enseigne (livrable 04).

## 9. Organisation

- **Sponsor** : directeur administratif et financier.
- **Chef de projet** : pilotage, planning, coordination PA Horizon et enseignes.
- **Équipe** : responsable SI finance, consultant SAP SD/FI, développeur middleware, deux key users (facturation clients, comptabilité fournisseurs).
- **Instances** : COPIL mensuel, comité projet hebdomadaire, point technique PA Horizon toutes les deux semaines.

Le détail des rôles est dans le livrable 08.

## 10. Principaux risques

| Risque | Impact | Parade |
| --- | --- | --- |
| Données clients incomplètes (SIREN, adressage) | Rejets en masse | Chantier de fiabilisation dès février, suivi hebdomadaire |
| Retard de raccordement d'une enseigne | Facture non reçue, retard de paiement | Suivi enseigne par enseigne dès mars, copie EDIFACT transitoire |
| Cas TVA mal couverts (remises, avoirs) | Rejets, factures non conformes | Livrable 04 dédié, cas testés en recette |
| Charge de l'équipe IT pendant l'été | Glissement du pilote | Gel SAP, renfort intégrateur provisionné |
| Pic de rejets à la bascule | Dégradation du DSO | Runbook rejets (livrable 07), hypercare renforcée |

Le registre complet est dans le livrable 09.

## 11. Décisions demandées au COPIL

1. Valider le périmètre et le hors-périmètre.
2. Valider le budget build de 425 k€ et le run de 72 k€ par an.
3. Valider le choix d'un format émis unique (UBL 2.1).
4. Valider le gel des évolutions SAP du 1er juin au 30 septembre 2026.
