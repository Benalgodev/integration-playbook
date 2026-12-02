# Notes — l'essentiel

## Chiffres clés

- Valmont Distribution : ETI de négoce, 320 M€ de CA, 780 salariés, SAP S/4HANA.
- 40 000 factures émises par an, dont 6 000 avoirs ; pic de 5 200 en décembre.
- 23 000 factures aux 6 enseignes (EDIFACT INVOIC D96A aujourd'hui), 12 500 aux grossistes.
- 4 500 opérations en e-reporting : 3 000 export, 1 500 B2C.
- 28 000 factures fournisseurs reçues par an, 450 fournisseurs actifs.
- Budget build 425 k€ ; run 72 k€ par an ; gain net 118 k€ par an ; ROI en 3 ans et 7 mois.

## Objectifs

- 100 % des factures B2B France via PA Horizon au 1er septembre 2026.
- Taux de rejet < 1,5 % à M+1, < 0,5 % à M+3.
- ≥ 85 % des factures fournisseurs intégrées sans ressaisie à M+3.
- DSO ≤ 52 jours ; coût par facture émise de 4,10 € à 1,60 €.

## Jalons

- Cadrage 23/01/2026 · recette 05/05–26/06 · pilote 15/07–14/08 · production 01/09 · hypercare jusqu'au 30/10 · bilan 20/11.

## Décisions

- Plateforme agréée unique : PA Horizon (émission, réception, e-reporting).
- Format émis unique : UBL 2.1 conforme EN 16931, conversion dans le middleware Valmont.
- Sortie SAP par IDoc INVOIC02 enrichi (SIREN, adressage, catégories de TVA).
- EDIFACT maintenu en copie technique transitoire, à confirmer par enseigne.
- Gel des évolutions SAP hors projet du 01/06 au 30/09/2026.

## Flux (02)

- F1 émission 35 500 (UBL via middleware) ; F2 copie EDIFACT 23 000 ; F3 réception 28 000 ; F4/F5 statuts CDAR ; F6 e-reporting 4 500 ; F7 paiement ~400 ; F8 annuaire de nuit.
- Middleware = seul point de conversion ; idempotence société+n°+exercice ; rattrapage statuts 6 h.
- Délais : émission < 15 min, statuts < 10 min, e-reporting J+1 avant 12 h ; pointe 240/jour en décembre.
- B2C agrégé par jour ; écart e-reporting > 0,01 € = alerte ; rapprochement fournisseur SIREN + BT-13 + montant.
