# 03 — Spécification de mapping SAP → EN 16931 → UBL

| Élément | Valeur |
| --- | --- |
| Projet | Raccordement de Valmont Distribution à PA Horizon |
| Version | 1.1 — 1.0 validée le 17/03/2026, amendée le 14/04/2026 ([livrable 04](04-strategie-tva.md)) |
| Rédaction | Chef de projet intégration |
| Relecture | Responsable comptabilité clients, expert SAP SD/FI, éditeur middleware |
| Flux concernés | F1 émission (35 500 factures/an) ; F6 e-reporting en lecture seule |

## 1. Objet et périmètre

Ce document fixe, champ par champ, comment une facture ou un avoir sortant de SAP S/4HANA devient une facture UBL 2.1 conforme EN 16931 déposée sur PA Horizon. Il sert de référence unique au développeur middleware, à l'équipe SAP et à la recette (livrable 05).

- Source : IDoc INVOIC02 (message INVOIC, type de base INVOIC02) émis par la sortie SD, enrichi du segment client `ZE1EDK_EINV` (décision de cadrage).
- Cible : `Invoice` ou `CreditNote` UBL 2.1, `CustomizationID` = `urn:cen.eu:en16931:2017`.
- Hors périmètre : réception fournisseurs (F3, mapping inverse traité par PA Horizon puis intégration MIRO), copie EDIFACT (F2, mapping existant inchangé).

Convention de lecture : `BT-xx` = Business Term, `BG-xx` = groupe de termes, « Obl. » = cardinalité minimale 1 dans la norme. Les XPath sont relatifs à la racine `/Invoice` (remplacer par `/CreditNote` et `CreditNoteLine` pour les avoirs).

## 2. Chaîne de transformation

```mermaid
flowchart LR
    A[SAP SD<br/>facture VF01] -->|IDoc INVOIC02<br/>+ ZE1EDK_EINV| B[Middleware Valmont]
    B --> C{Contrôles<br/>pré-émission}
    C -->|OK| D[Mapping<br/>EN 16931 → UBL 2.1]
    C -->|KO| E[File d'anomalies<br/>runbook 07]
    D --> F[Validation XSD<br/>+ Schematron EN 16931]
    F -->|OK| G[PA Horizon]
    F -->|KO| E
```

Le middleware est le seul point de conversion (décision 02) : aucune règle métier n'est codée dans PA Horizon.

## 3. Enrichissement SAP : segment `ZE1EDK_EINV`

Six informations absentes de l'IDoc standard sont ajoutées par une sortie utilisateur (user-exit `EXIT_SAPLVEDF_002`), chiffrée à 9 jours de développement SAP.

| Champ Z | Contenu | Source SAP | Alimente |
| --- | --- | --- | --- |
| `SIREN_VEND` | SIREN Valmont (fictif 999 412 337) | Table société T001Z | BT-30 |
| `SIREN_ACH` | SIREN du client | Fiche client KNA1-STCD2 | BT-47 |
| `ROUTAGE_ACH` | Identifiant d'adressage annuaire | Table Z `ZEINV_ROUTE` alimentée par F8 | BT-49 |
| `CADRE_FACT` | Cadre de facturation B1, S1, M1, B2… | Type de facture + type d'article | BT-23 |
| `REF_ACHETEUR` | Code service exécutant ou référence acheteur | Commande client VBKD-BSTKD_E | BT-10 |
| `NATURE_OP` | Livraison de biens, prestation ou mixte | Groupe d'articles MARA-MTART | Mentions BT-22 |

## 4. Mapping de l'en-tête (BG-0 à BG-22)

| BT | Libellé | Obl. | Segment / champ IDoc | XPath UBL | Règle de transformation |
| --- | --- | --- | --- | --- | --- |
| BT-1 | Numéro de facture | Oui | E1EDK01-BELNR | `cbc:ID` | Repris tel quel, 10 caractères, unicité société + exercice (BR-02) |
| BT-2 | Date de facture | Oui | E1EDK03 IDDAT=`012` | `cbc:IssueDate` | `AAAAMMJJ` → `AAAA-MM-JJ` |
| BT-3 | Type de facture | Oui | E1EDK01-BSART | `cbc:InvoiceTypeCode` | `INVO` → 380, `CRME` → 381, acompte → 386, remise de fin d'année → 262 |
| BT-5 | Devise | Oui | E1EDK01-CURCY | `cbc:DocumentCurrencyCode` | ISO 4217 ; EUR pour 99,6 % du volume |
| BT-9 | Date d'échéance | Non | E1EDK03 IDDAT=`028` | `cbc:DueDate` | Obligatoire en France si montant dû > 0 |
| BT-10 | Référence acheteur | Non | `ZE1EDK_EINV-REF_ACHETEUR` | `cbc:BuyerReference` | Obligatoire pour 4 enseignes sur 6 |
| BT-13 | Référence commande | Non | E1EDK02 QUALF=`001` | `cac:OrderReference/cbc:ID` | Clé de rapprochement côté client |
| BT-16 | Avis d'expédition | Non | E1EDK02 QUALF=`012` | `cac:DespatchDocumentReference/cbc:ID` | Numéro de livraison SAP |
| BT-20 | Conditions de paiement | Non | E1EDK18 (texte ZTERM) | `cac:PaymentTerms/cbc:Note` | Libellé ZTERM, ex. « 45 jours fin de mois » |
| BT-22 | Note | Non | Constantes + `NATURE_OP` | `cbc:Note` | Mentions légales préfixées `#PMT#`, `#PMD#`, `#AAB#` (voir §7) |
| BT-23 | Cadre de facturation | Non | `ZE1EDK_EINV-CADRE_FACT` | `cbc:ProfileID` | Obligatoire au titre de la réforme |
| BT-24 | Spécification | Oui | Constante | `cbc:CustomizationID` | `urn:cen.eu:en16931:2017` |
| BT-25 | Facture d'origine | Non | E1EDK02 QUALF=`009` (avoir) | `cac:BillingReference/cac:InvoiceDocumentReference/cbc:ID` | Obligatoire pour 381 (pas pour 262) ; absent → rejet pré-émission |
| BT-72 | Date de livraison | Non | E1EDK03 IDDAT=`035` | `cac:Delivery/cbc:ActualDeliveryDate` | Si absente, date de facture |
| BT-81 | Moyen de paiement | Oui si BG-16 | Constante | `cac:PaymentMeans/cbc:PaymentMeansCode` | 30 virement ; 49 prélèvement pour 3 grossistes |
| BT-84 | IBAN du bénéficiaire | Non | E1EDK28-ACNUM | `cac:PaymentMeans/cac:PayeeFinancialAccount/cbc:ID` | IBAN fictif FR76 3000 4000 0100 0000 1234 567 |

## 5. Mapping des parties (BG-4, BG-7, BG-13)

| BT | Libellé | Obl. | Segment / champ IDoc | XPath UBL | Règle |
| --- | --- | --- | --- | --- | --- |
| BT-27 | Raison sociale vendeur | Oui | E1EDKA1 PARVW=`RS`-NAME1 | `cac:AccountingSupplierParty/cac:Party/cac:PartyLegalEntity/cbc:RegistrationName` | « Valmont Distribution SAS » |
| BT-30 | SIREN vendeur | Non | `ZE1EDK_EINV-SIREN_VEND` | `…/cac:PartyLegalEntity/cbc:CompanyID[@schemeID='0002']` | 9 chiffres, contrôle de Luhn |
| BT-31 | TVA vendeur | Oui si BT-32 absent | E1EDK01-KUNDEUINR | `…/cac:PartyTaxScheme/cbc:CompanyID` | FR + clé + SIREN |
| BT-34 | Adresse électronique vendeur | Oui | Constante | `cac:AccountingSupplierParty/cac:Party/cbc:EndpointID[@schemeID='0225']` | SIREN Valmont |
| BT-35/37/38/40 | Adresse vendeur | Oui (BT-40) | E1EDKA1 RS : STRAS, ORT01, PSTLZ, LAND1 | `…/cac:PostalAddress/cbc:StreetName`, `cbc:CityName`, `cbc:PostalZone`, `cac:Country/cbc:IdentificationCode` | Pays ISO 3166 |
| BT-44 | Raison sociale acheteur | Oui | E1EDKA1 PARVW=`RE`-NAME1 | `cac:AccountingCustomerParty/cac:Party/cac:PartyLegalEntity/cbc:RegistrationName` | Payeur facturé, pas le livré |
| BT-47 | SIREN acheteur | Non | `ZE1EDK_EINV-SIREN_ACH` | `…/cac:PartyLegalEntity/cbc:CompanyID[@schemeID='0002']` | Obligatoire B2B France ; absent → anomalie A-01 |
| BT-48 | TVA acheteur | Non | E1EDKA1 RE-STCEG | `…/cac:PartyTaxScheme/cbc:CompanyID` | Obligatoire en autoliquidation et intracom |
| BT-49 | Adresse électronique acheteur | Oui | `ZE1EDK_EINV-ROUTAGE_ACH` | `cac:AccountingCustomerParty/cac:Party/cbc:EndpointID[@schemeID='0225']` | Issu de l'annuaire (F8) ; absent → anomalie A-02 |
| BT-50/52/53/55 | Adresse acheteur | Oui (BT-55) | E1EDKA1 RE : STRAS, ORT01, PSTLZ, LAND1 | `…/cac:PostalAddress/…` | Idem vendeur |
| BT-70/75/80 | Lieu de livraison | Non | E1EDKA1 PARVW=`WE` | `cac:Delivery/cac:DeliveryLocation/cac:Address/…` | Renseigné si livré ≠ facturé (68 % des factures enseignes) |

## 6. Mapping des lignes, remises et totaux

### 6.1 Lignes (BG-25)

| BT | Libellé | Obl. | Segment / champ IDoc | XPath UBL (sous `cac:InvoiceLine`) | Règle |
| --- | --- | --- | --- | --- | --- |
| BT-126 | N° de ligne | Oui | E1EDP01-POSEX | `cbc:ID` | Sans zéros de tête |
| BT-129 | Quantité facturée | Oui | E1EDP01-MENGE | `cbc:InvoicedQuantity` | Négative réservée à la reprise d'acompte ; avoirs avec quantités positives |
| BT-130 | Unité | Oui | E1EDP01-MENEE | `cbc:InvoicedQuantity/@unitCode` | Table de conversion §6.4 |
| BT-131 | Montant net ligne | Oui | E1EDP26 QUALF=`003` | `cbc:LineExtensionAmount` | = BT-129 × BT-146 / BT-149 − remises ligne (BR-LIN-04) |
| BT-136 | Remise ligne | Non | E1EDP05 ALCKZ=`-` | `cac:AllowanceCharge[cbc:ChargeIndicator='false']/cbc:Amount` | Code motif BT-140 = 95 |
| BT-146 | Prix net unitaire | Oui | E1EDP01-VPREI | `cac:Price/cbc:PriceAmount` | Jamais négatif (BR-27) |
| BT-149 | Quantité de base du prix | Non | E1EDP01-PEINH | `cac:Price/cbc:BaseQuantity` | Prix au cent ou au mille fréquents |
| BT-151 | Catégorie de TVA ligne | Oui | E1EDP04-MWSKZ | `cac:Item/cac:ClassifiedTaxCategory/cbc:ID` | Table §6.3 |
| BT-152 | Taux de TVA ligne | Non | E1EDP04-MSATZ | `cac:Item/cac:ClassifiedTaxCategory/cbc:Percent` | Absent si catégorie O |
| BT-153 | Désignation | Oui | E1EDP19 QUALF=`002`-KTEXT | `cac:Item/cbc:Name` | Tronquée à 200 caractères |
| BT-155 | Référence vendeur | Non | E1EDP19 QUALF=`002`-IDTNR | `cac:Item/cac:SellersItemIdentification/cbc:ID` | Code article SAP |
| BT-157 | GTIN | Non | E1EDP19 QUALF=`003`-IDTNR | `cac:Item/cac:StandardItemIdentification/cbc:ID[@schemeID='0160']` | Obligatoire contractuellement pour les 6 enseignes |

### 6.2 Remises de pied et totaux (BG-20, BG-22, BG-23)

| BT | Libellé | Obl. | Source | XPath UBL | Règle |
| --- | --- | --- | --- | --- | --- |
| BT-92 | Remise document | Non | E1EDK05 ALCKZ=`-` | `cac:AllowanceCharge[cbc:ChargeIndicator='false']/cbc:Amount` | Remise logistique ou escompte ; RFA traitées au livrable 04 |
| BT-95 | TVA de la remise | Oui si BT-92 | E1EDK05-MWSKZ | `cac:AllowanceCharge/cac:TaxCategory/cbc:ID` | Une remise par catégorie de TVA |
| BT-99 | Frais document | Non | E1EDK05 ALCKZ=`+` | `cac:AllowanceCharge[cbc:ChargeIndicator='true']/cbc:Amount` | Frais de port ; 7 % des factures grossistes |
| BT-106 | Somme des lignes | Oui | **Recalculé** | `cac:LegalMonetaryTotal/cbc:LineExtensionAmount` | Σ BT-131 (BR-CO-10) |
| BT-109 | Total HT | Oui | **Recalculé**, comparé à E1EDS01 SUMID=`010` | `cac:LegalMonetaryTotal/cbc:TaxExclusiveAmount` | BT-106 − BT-107 + BT-108 (BR-CO-13) |
| BT-110 | Total TVA | Non | **Recalculé**, comparé à E1EDS01 SUMID=`005` | `cac:TaxTotal/cbc:TaxAmount[@currencyID]` | Σ BT-117 (BR-CO-14) |
| BT-112 | Total TTC | Oui | **Recalculé**, comparé à E1EDS01 SUMID=`011` | `cac:LegalMonetaryTotal/cbc:TaxInclusiveAmount` | BT-109 + BT-110 (BR-CO-15) |
| BT-113 | Acompte versé | Non | E1EDK05 condition `ZACP` | `cac:LegalMonetaryTotal/cbc:PrepaidAmount` | Autres montants déjà payés ; les acomptes sont repris en ligne négative |
| BT-115 | Net à payer | Oui | **Recalculé** | `cac:LegalMonetaryTotal/cbc:PayableAmount` | BT-112 − BT-113 + BT-114 (BR-CO-16) |
| BT-116 | Base par taux | Oui | **Recalculé** | `cac:TaxTotal/cac:TaxSubtotal/cbc:TaxableAmount` | Une occurrence BG-23 par couple catégorie + taux (BR-CO-18) |
| BT-117 | TVA par taux | Oui | **Recalculé** | `cac:TaxTotal/cac:TaxSubtotal/cbc:TaxAmount` | Arrondi au centime, demi-supérieur, sur la base (BR-CO-17) |
| BT-118/119 | Catégorie et taux | Oui | E1EDK04-MWSKZ, MSATZ | `cac:TaxSubtotal/cac:TaxCategory/cbc:ID`, `cbc:Percent` | Table §6.3 |
| BT-120/121 | Motif d'exonération | Oui si E, G, K, AE | Table §6.3 | `cac:TaxSubtotal/cac:TaxCategory/cbc:TaxExemptionReason`, `cbc:TaxExemptionReasonCode` | Code VATEX |

Décision D-03-1 : les totaux sont **recalculés** par le middleware à partir des lignes, puis comparés aux totaux SAP (E1EDS01). Un écart supérieur à 0,01 € bloque l'émission (anomalie A-05) au lieu de produire une facture rejetée par PA Horizon. Seuil aligné sur l'alerte e-reporting du livrable 02.

### 6.3 Codes TVA SAP → catégories EN 16931

| MWSKZ SAP | Taux | BT-118 | Code VATEX (BT-121) | Volume annuel estimé |
| --- | --- | --- | --- | --- |
| A1 | 20 % | S | — | 31 200 factures |
| A2 | 10 % | S | — | 2 100 |
| A3 | 5,5 % | S | — | 1 600 |
| AE | 0 % | AE | VATEX-EU-AE | 380 (cas d'autoliquidation, détail au livrable 04) |
| K0 | 0 % | K | VATEX-EU-IC | 220 (intracommunautaire : e-reporting F6, hors F1) |
| A0 | 0 % | G | VATEX-EU-G | Export : e-reporting uniquement, hors F1 |

Un code MWSKZ absent de cette table bloque l'émission (anomalie A-04). Toute création de code TVA dans SAP passe désormais par une demande de modification de cette table (circuit de décision au livrable 08).

### 6.4 Unités SAP → UN/ECE Rec 20

| MENEE SAP | Code UN/ECE | Libellé | Part des lignes |
| --- | --- | --- | --- |
| ST | H87 | Pièce | 61 % |
| KAR | XCT | Carton | 22 % |
| PAL | XPX | Palette | 9 % |
| KG | KGM | Kilogramme | 6 % |
| L | LTR | Litre | 2 % |

## 7. Mentions légales françaises (BT-22)

Trois notes sont générées systématiquement, en constantes paramétrables dans le middleware :

| Code sujet | Contenu |
| --- | --- |
| `PMT` | Indemnité forfaitaire pour frais de recouvrement en cas de retard de paiement : 40 € |
| `PMD` | Pénalités de retard : 3 fois le taux d'intérêt légal |
| `AAB` | Pas d'escompte pour paiement anticipé |

Les notes d'escompte (`AAB`) sont remplacées par la condition réelle pour les 3 grossistes qui en bénéficient (2 % à 10 jours).

## 8. Contrôles pré-émission et codes d'anomalie

| Code | Contrôle | Règle EN 16931 / réforme | Fréquence estimée en recette |
| --- | --- | --- | --- |
| A-01 | SIREN acheteur absent ou invalide | Exigence réforme (BT-47) | 3,1 % des clients (≈ 210 fiches à corriger avant le pilote) |
| A-02 | Client absent de l'annuaire | BT-49 obligatoire (BR-63) | 1,8 % |
| A-03 | Avoir sans facture d'origine | BT-25 | 0,9 % des avoirs |
| A-04 | Code TVA inconnu | BR-CO-18, BR-S-08 | < 0,1 % |
| A-05 | Écart totaux SAP / recalcul > 0,01 € | BR-CO-13 à BR-CO-16 | 0,4 % (arrondis par ligne de SAP) |
| A-06 | Unité non convertible | BT-130 | < 0,1 % |
| A-07 | Échec XSD ou Schematron EN 16931 | Ensemble des BR | Objectif 0 % en production |

Les anomalies alimentent la file de traitement décrite au runbook rejets (livrable 07) ; le délai cible de correction est J+1 pour respecter l'objectif de rejets PA Horizon < 1,5 % à M+1.

## 9. Exemple de sortie (extrait)

```xml
<Invoice xmlns="urn:oasis:names:specification:ubl:schema:xsd:Invoice-2"
         xmlns:cac="urn:oasis:names:specification:ubl:schema:xsd:CommonAggregateComponents-2"
         xmlns:cbc="urn:oasis:names:specification:ubl:schema:xsd:CommonBasicComponents-2">
  <cbc:CustomizationID>urn:cen.eu:en16931:2017</cbc:CustomizationID>
  <cbc:ProfileID>B1</cbc:ProfileID>
  <cbc:ID>9026004417</cbc:ID>
  <cbc:IssueDate>2026-09-14</cbc:IssueDate>
  <cbc:DueDate>2026-10-31</cbc:DueDate>
  <cbc:InvoiceTypeCode>380</cbc:InvoiceTypeCode>
  <cbc:DocumentCurrencyCode>EUR</cbc:DocumentCurrencyCode>
  <cbc:BuyerReference>MAG-0412</cbc:BuyerReference>
  <cac:OrderReference><cbc:ID>CDE-778120</cbc:ID></cac:OrderReference>
  <!-- parties, livraison, paiement : voir §4 et §5 -->
  <cac:TaxTotal>
    <cbc:TaxAmount currencyID="EUR">256.80</cbc:TaxAmount>
    <cac:TaxSubtotal>
      <cbc:TaxableAmount currencyID="EUR">1284.00</cbc:TaxableAmount>
      <cbc:TaxAmount currencyID="EUR">256.80</cbc:TaxAmount>
      <cac:TaxCategory>
        <cbc:ID>S</cbc:ID>
        <cbc:Percent>20</cbc:Percent>
        <cac:TaxScheme><cbc:ID>VAT</cbc:ID></cac:TaxScheme>
      </cac:TaxCategory>
    </cac:TaxSubtotal>
  </cac:TaxTotal>
  <cac:LegalMonetaryTotal>
    <cbc:LineExtensionAmount currencyID="EUR">1284.00</cbc:LineExtensionAmount>
    <cbc:TaxExclusiveAmount currencyID="EUR">1284.00</cbc:TaxExclusiveAmount>
    <cbc:TaxInclusiveAmount currencyID="EUR">1540.80</cbc:TaxInclusiveAmount>
    <cbc:PayableAmount currencyID="EUR">1540.80</cbc:PayableAmount>
  </cac:LegalMonetaryTotal>
  <!-- lignes : voir §6.1 -->
</Invoice>
```

## 10. Décisions et points ouverts

| Réf. | Décision ou question | Statut | Porteur | Échéance |
| --- | --- | --- | --- | --- |
| D-03-1 | Totaux recalculés par le middleware, écart > 0,01 € bloquant | Décidé | Chef de projet | 17/03/2026 |
| D-03-2 | Enrichissement par segment `ZE1EDK_EINV` plutôt que lecture directe des tables SAP | Décidé | Expert SAP | 17/03/2026 |
| D-03-3 | Avoirs émis en `CreditNote` (381) avec montants positifs, jamais en facture négative | Décidé | Comptabilité clients | 17/03/2026 |
| Q-03-1 | Reprise des 210 SIREN clients manquants : campagne ADV ou appel à une base externe | Ouvert | ADV | 30/04/2026 |
| Q-03-2 | Les 2 enseignes sans BT-10 obligatoire l'imposeront-elles en 2027 ? | Ouvert | Responsable relation enseignes | 31/05/2026 |

Ce mapping couvre une soixantaine de BT, soit tous ceux qu'alimentent les factures Valmont ; les cas TVA particuliers (autoliquidation, acomptes, RFA, factures mixtes) seront détaillés au livrable 04 (voir le [plan des livrables](../PLAN.md)).
