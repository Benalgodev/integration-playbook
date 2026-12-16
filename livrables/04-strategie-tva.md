# 04 — Stratégie TVA et cas particuliers

| Élément | Valeur |
| --- | --- |
| Projet | Raccordement de Valmont Distribution à PA Horizon |
| Version | 1.0 — arbitrée en atelier TVA du 14/04/2026 |
| Rédaction | Chef de projet intégration |
| Relecture | Responsable comptabilité clients, responsable fiscal, expert SAP SD/FI |
| Documents liés | [Cartographie des flux](02-cartographie-des-flux.md), [spec de mapping](03-spec-mapping.md) |

## 1. Objet

Ce document fixe le traitement des opérations qui sortent de la facture de vente simple à 20 %. Chaque cas reçoit une règle, un paramétrage et un cas de test repris au livrable 05.

Les références réglementaires et les pratiques de place sont à revalider par le responsable fiscal avant la mise en production.

## 2. Vue d'ensemble

| Cas | Volume annuel | Type (BT-3) | Cadre (BT-23) | Flux | Test |
| --- | --- | --- | --- | --- | --- |
| Vente de biens France | ≈ 28 400 | 380 | B1 | F1 | CP-01 |
| Facture mixte biens et services | ≈ 350 | 380 | M1 | F1, F7 | CP-02 |
| Prestation seule | ≈ 50 | 380 | S1 | F1, F7 | CP-03 |
| Autoliquidation (déchets) | 380 | 380 | B1 | F1 | CP-04 |
| Livraison intracommunautaire | 220 | 380 | B1 | **F6** | CP-05 |
| Export hors UE | dans les 3 000 export | 380 | B1 | F6 | CP-06 |
| Facture d'acompte | ≈ 60 | 386 | B1 | F1, F7 | CP-07 |
| Facture définitive après acompte | ≈ 60 | 380 | B4 | F1 | CP-08 |
| Avoir sur retour ou litige | ≈ 5 936 | 381 | B1 | F1 | CP-09 |
| Avoir de remise de fin d'année | 64 | 262 | B1 | F1 | CP-10 |

Les lignes marquées F1 totalisent environ 35 280 documents, avoirs compris (chiffres arrondis).

## 3. Taux et catégories

La table des codes TVA SAP du [livrable 03](03-spec-mapping.md#63-codes-tva-sap--catégories-en-16931) reste la référence. Trois règles de gestion la complètent :

- le taux est déterminé par la fiche article et la date de livraison, jamais saisi à la main sur la commande ;
- une facture multi-taux porte un bloc de ventilation (BG-23) par couple catégorie et taux (BR-S-08) ;
- la TVA est calculée sur la base cumulée de chaque bloc puis arrondie (BR-CO-17), et non ligne par ligne.

Valmont **n'opte pas** pour la TVA sur les débits : sur les services, la TVA reste exigible à l'encaissement et le e-reporting de paiement (F7) est maintenu.

## 4. Correction : les livraisons intracommunautaires sortent de F1

La cartographie et le mapping classaient les 220 factures `K0` dans l'émission électronique. C'est une erreur : un client établi hors de France ne relève pas de la facturation électronique domestique, mais du **e-reporting de transaction**.

| Flux | Avant | Après |
| --- | --- | --- |
| F1 émission électronique | 35 500 | **35 280** |
| F6 e-reporting de transaction | 4 500 | **4 720** |

- La facture continue d'être envoyée au client par le canal actuel (PDF ou EDIFACT).
- F6 transmet les données facture par facture, sans l'agrégation quotidienne réservée au B2C.
- `VATEX-EU-IC` impose le numéro de TVA des deux parties (BR-IC-02), la date de livraison BT-72 (BR-IC-11) et le pays de livraison BT-80 (BR-IC-12).
- Le total des factures émises est inchangé : 40 000.

## 5. Autoliquidation

Périmètre Valmont : la vente de cartons et de films plastiques usagés des deux entrepôts à un récupérateur (déchets et matières de récupération, article 283-2 sexies du CGI).

- Catégorie `AE`, taux 0, motif `VATEX-EU-AE` et mention « Autoliquidation ».
- Numéro de TVA vendeur et identifiant TVA ou légal de l'acheteur obligatoires (BR-AE-02).
- Pas de données de paiement au titre de F7 : les opérations autoliquidées en sont exclues.
- Contrôle pré-émission : un article de la famille « déchets » avec un code `A1` bloque la facture (anomalie A-04 étendue à la cohérence article / code TVA).

## 6. Factures mixtes

Cas type : marchandises et prestation logistique refacturée (préparation spécifique, livraison express) sur la même facture.

| Ligne | Base HT | Taux | Exigibilité |
| --- | --- | --- | --- |
| Marchandises | 4 000,00 € | 20 % | Livraison |
| Préparation spécifique | 150,00 € | 20 % | Encaissement |

- Le cadre `M1` signale la coexistence de biens et de services.
- Le transport accessoire à une vente, non facturé comme prestation distincte, suit le régime du bien : la facture reste en `B1`.
- F7 ne porte que sur la quote-part services (ici 180,00 € TTC). SAP marque les articles de service pour que le middleware calcule cette part à l'encaissement.

## 7. Acomptes

Concernés : les commandes à marque de distributeur et les fabrications spéciales, avec 30 % à la commande.

**Décision D-04-2 : reprise de l'acompte à la ligne.** La facture définitive porte une ligne négative qui référence la facture d'acompte. C'est la méthode privilégiée par l'administration : la TVA déjà facturée n'est pas déclarée deux fois. La reprise en pied par BT-113, prévue au mapping 1.0, est abandonnée.

| Montant | Acompte (386) | Définitive (380, B4) |
| --- | --- | --- |
| Ligne marchandises HT | — | 12 000,00 € |
| Ligne acompte HT | 3 600,00 € | −3 600,00 € |
| Total HT (BT-109) | 3 600,00 € | 8 400,00 € |
| TVA 20 % (BT-110) | 720,00 € | 1 680,00 € |
| Net à payer (BT-115) | 4 320,00 € | 10 080,00 € |

- La ligne de reprise s'écrit avec une quantité de −1 et un prix positif (BR-27 interdit le prix négatif).
- La référence à la facture d'acompte est obligatoire sur la ligne de reprise.
- L'encaissement de l'acompte est déclaré (statut « Encaissée », voir livrable 06), y compris sur des biens.

## 8. Avoirs

### 8.1 Retours et litiges (381)

- Montants et quantités positifs, `CreditNote` (décision D-03-3).
- Référence à la facture d'origine obligatoire (BT-25) ; sa date (BT-26) est renseignée dès maintenant, sans attendre l'échéance de septembre 2027.
- L'avoir reprend la catégorie et le taux de la facture d'origine, même si le taux de l'article a changé depuis.

### 8.2 Remises de fin d'année (262)

Deux situations à ne pas confondre :

| Situation | Document | Qui l'émet | Flux |
| --- | --- | --- | --- |
| Remise conditionnelle sur les achats du client | Avoir 262 | Valmont | F1 |
| Coopération commerciale rendue par l'enseigne | Facture de service | L'enseigne | F3 |

L'avoir de remise porte la période couverte (BT-73, BT-74) et la référence du contrat (BT-12) à la place d'une liste de factures. Volume : 6 enseignes par trimestre et 40 grossistes par an, soit 64 avoirs, environ 2,4 M€ HT.

La remise est ventilée au prorata du chiffre d'affaires de la période par taux, l'écart d'arrondi étant porté sur le bloc le plus élevé. Exemple, 2 % sur 1 250 000 € HT :

| Taux | Part du CA | Remise HT | TVA |
| --- | --- | --- | --- |
| 20 % | 80 % | 20 000,00 € | 4 000,00 € |
| 5,5 % | 20 % | 5 000,00 € | 275,00 € |
| **Total** | 100 % | **25 000,00 €** | **4 275,00 €** |

Net de l'avoir : 29 275,00 € TTC.

## 9. Remises, escompte et palettes

- Remise en ligne (BG-27) ou en pied (BG-20) : une remise de pied par catégorie et taux.
- Escompte des 3 grossistes (2 % à 10 jours) : facture au prix plein, condition en BT-20 et note `AAB`. **Décision D-04-3 :** escompte « net de taxe », sans avoir ni régularisation de TVA, avec la mention correspondante.
- Unités gratuites : ligne à quantité réelle, avec une remise ligne de 100 %.
- Palettes consignées : échangées, non facturées. Une palette non rendue est facturée comme une vente à 20 %. La catégorie `O` est à éviter : elle ne peut pas cohabiter avec d'autres catégories sur une même facture (BR-O-11).

## 10. Impacts sur le mapping et le projet

La spec de mapping passe en version 1.1 :

| Champ | Changement |
| --- | --- |
| BT-3 | `262` pour le type de commande SAP des remises de fin d'année |
| BT-25 | Non exigé sur un 262 ; l'anomalie A-03 ne concerne que les 381 |
| BT-113 | Plus alimenté par `ZACP` pour les acomptes : ligne négative |
| `K0` | Routage vers F6 au lieu de F1 |
| F7 | ≈ 400 → ≈ 460 encaissements à déclarer (ajout des acomptes) |

Charge supplémentaire estimée : **6 jours** (2 SAP, 3 middleware, 1 recette), soit environ 4 k€, absorbés par la provision pour aléas (39 k€) du budget de 425 k€.

## 11. Décisions et questions ouvertes

| Réf. | Sujet | État | Porteur | Échéance |
| --- | --- | --- | --- | --- |
| D-04-1 | Intracommunautaire en e-reporting (F6) | Décidé | Responsable fiscal | 14/04/2026 |
| D-04-2 | Acomptes repris à la ligne | Décidé | Comptabilité clients | 14/04/2026 |
| D-04-3 | Escompte net de taxe | Décidé | Responsable fiscal | 14/04/2026 |
| D-04-4 | Pas d'option pour la TVA sur les débits | Décidé | Direction financière | 14/04/2026 |
| Q-04-1 | Achats auprès de fournisseurs étrangers : volume à ajouter à F6 (acquisitions non comptées au cadrage) | Ouvert | Comptabilité fournisseurs | 30/04/2026 |
| Q-04-2 | Les 6 enseignes acceptent-elles un avoir 262 sans liste de factures dans leur rapprochement ? | Ouvert | Responsable relation enseignes | 30/04/2026 |
