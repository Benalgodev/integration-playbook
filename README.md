# Integration Playbook — Valmont Distribution × PA Horizon

Dossier projet d'un chef de projet facturation électronique : raccordement d'une ETI à une plateforme agréée pour la réforme française de la facture électronique 2026-2027.

> Cas d'étude entièrement fictif. Valmont Distribution, PA Horizon, les personnes, les montants et les volumes sont inventés.

## Le problème métier

Valmont Distribution est une ETI de négoce (épicerie sèche et produits d'hygiène) qui vend à la grande distribution et à des grossistes. Elle émet environ **40 000 factures par an** depuis **SAP S/4HANA**, dont plus de la moitié en **EDIFACT INVOIC** vers les enseignes de la grande distribution.

Avec la réforme, Valmont doit :

- **recevoir** toutes ses factures fournisseurs au format électronique à partir du 1er septembre 2026 ;
- **émettre** ses factures B2B domestiques au format électronique à la même date, en tant qu'ETI ;
- **transmettre** les données de transaction hors B2B domestique (international, B2C) et de paiement au titre du **e-reporting** ;
- **suivre** le cycle de vie des factures (statuts obligatoires) et l'intégrer à ses processus comptables.

Valmont a choisi de passer par une plateforme agréée unique, **PA Horizon**, pour l'émission, la réception et le e-reporting.

## Ce que contient le dossier

| Fichier | Rôle |
| --- | --- |
| [PLAN.md](PLAN.md) | La liste des 7 livrables du projet |
| [ROADMAP.md](ROADMAP.md) | L'avancement, une case par livrable |
| [NOTES.md](NOTES.md) | Les chiffres clés et les décisions, en 30 lignes |
| [livrables/](livrables/) | Les livrables, numérotés de 01 à 07 |

## De la spec au code

Le middleware décrit ici a son pendant exécutable : [erp-hub](https://github.com/Benalgodev/edi-bridge), un hub d'intégration testé contre un vrai Odoo.

## Comment le lire

1. Commencer par [NOTES.md](NOTES.md) pour avoir l'essentiel en deux minutes.
2. Lire la [note de cadrage](livrables/01-note-de-cadrage.md) : périmètre, volumes, objectifs, budget, jalons.
3. Suivre ensuite les livrables dans l'ordre de [PLAN.md](PLAN.md) : chacun s'appuie sur les précédents.

## Contrôles automatiques

Une CI GitHub Actions vérifie à chaque push le style markdown et les liens internes du dossier.
