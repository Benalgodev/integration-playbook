# Notes — l'essentiel

## Chiffres clés, objectifs, jalons

- Valmont Distribution : ETI de négoce, 320 M€ de CA, 780 salariés, SAP S/4HANA.
- 40 000 factures émises/an dont 6 000 avoirs (pic 5 200 en décembre) : 23 000 aux 6 enseignes (EDIFACT D96A), 12 500 aux grossistes, 4 500 e-reporting (3 000 export, 1 500 B2C). Réception : 28 000 factures fournisseurs reçues par an, 450 fournisseurs actifs.
- Budget build 425 k€ ; run 72 k€ par an ; gain net 118 k€ par an ; ROI en 3 ans et 7 mois.
- 100 % B2B France via PA Horizon au 01/09/2026 ; rejets < 1,5 % à M+1, < 0,5 % à M+3.
- ≥ 85 % factures fournisseurs sans ressaisie à M+3 ; DSO ≤ 52 j ; coût/facture 4,10 € → 1,60 €.
- Jalons : cadrage 23/01/2026 · recette 05/05–26/06 · pilote 15/07–14/08 · production 01/09 · hypercare jusqu'au 30/10 · bilan 20/11.

## Décisions

- PA Horizon unique ; format émis UBL 2.1 EN 16931, converti dans le middleware Valmont.
- Sortie SAP par IDoc INVOIC02 enrichi (SIREN, adressage, catégories de TVA).
- EDIFACT maintenu en copie technique transitoire, à confirmer par enseigne.
- Gel des évolutions SAP hors projet du 01/06 au 30/09/2026.

## Flux (02, corrigé par 04)

- F1 émission 35 280 (UBL via middleware) ; F2 copie EDIFACT 23 000 ; F3 réception 28 000 ; F4/F5 statuts CDAR ; F6 e-reporting 4 720 ; F7 paiement ~460 ; F8 annuaire de nuit.
- Middleware = seul point de conversion ; idempotence société+n°+exercice ; rattrapage statuts 6 h.
- Délais : émission < 15 min, statuts < 10 min, e-reporting J+1 avant 12 h ; pointe 240/jour en décembre ; B2C agrégé par jour ; écart e-reporting > 0,01 € = alerte ; rapprochement fournisseur SIREN + BT-13 + montant.

## Mapping (03)

- Source IDoc INVOIC02 + segment Z `ZE1EDK_EINV` (SIREN vendeur/acheteur, routage annuaire BT-49, cadre BT-23, BT-10) ; cible UBL 2.1 ; avoirs en CreditNote 381 (RFA : 262) montants positifs.
- Totaux recalculés par le middleware, écart > 0,01 € vs E1EDS01 bloquant ; anomalies pré-émission A-01 (SIREN) à A-07 (Schematron) → runbook 07.
- TVA : A1/A2/A3 → S 20/10/5,5 ; AE → AE ; K0 → K ; A0 → G (export, e-reporting). 210 SIREN clients manquants (Q-03-1).
- TVA (04) : intracom 220 en F6 ; pas d'option débits ; acomptes repris en ligne négative (B4, pas BT-113) ; 64 avoirs RFA 262 (BG-14 + BT-12) ; escompte net de taxe ; tests CP-01 à CP-10 ; ouverts Q-04-1 (achats étrangers en F6), Q-04-2.
