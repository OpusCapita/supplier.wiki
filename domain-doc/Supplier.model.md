# Entities

* [Supplier](#supplier)

## Supplier
Supplier - organization that provides Products to buyers.

##### Attributes

| Name | Type | Attributes | Key Target | Description |
|------|:----:|:----------:|:----------:|------------:|
| id | STRING(30) | PK, NN |  | Unique identifier |
| supplierId | VIRTUAL() |  |  |  |
| parentId | STRING(30) |  |  |  |
| hierarchyId | STRING(900) |  |  |  |
| name | STRING(100) | NN |  |  |
| supplierName | VIRTUAL() |  |  |  |
| foundedOn | DATE() |  |  |  |
| legalForm | STRING(250) |  |  |  |
| commercialRegisterNo | STRING(250) |  |  |  |
| cityOfRegistration | STRING(250) | NN |  | A supplier's city of registration |
| countryOfRegistration | STRING(250) | NN |  | A supplier's country of registration as in ISO 3166-1 alpha2 |
| currencyId | STRING(3) |  |  | A supplier's default currency as in ISO 4217 ID of currency |
| taxIdentificationNo | STRING(250) |  |  | A Tax Identification Number or TIN |
| vatIdentificationNo | STRING(250) |  |  | A value added tax identification number or VAT identification number (VATIN) |
| globalLocationNo | STRING(250) |  |  | A Global Location Number (GLN) is a unique number that is assigned to locations to enable them to be identified uniquely worldwide. See https://en.wikipedia.org/wiki/Global_Location_Number |
| homePage | STRING(250) |  |  | Company homepage url |
| role | STRING(25) | NN |  |  |
| dunsNo | STRING(250) |  |  | Duns stands for 'Data Universal Numbering System'. It is a nine-digit number issued by D&B (Dun & Bradstreet) and assigned to each business location in the D&B database |
| ovtNo | STRING(250) |  |  | The Finnish Party Identification number (OVT-number) is a 12-17 digit number and it is generated from Business ID. |
| status | STRING(100) |  |  |  |
| noVatReason | STRING(500) |  |  |  |
| rejectionReason | STRING(2000) |  |  |  |
| subEntityCode | STRING(30) |  |  |  |
| changedBy | STRING(60) |  |  |  |
| createdBy | STRING(60) |  |  |  |
| createdOn | DATE() |  |  |  |
| changedOn | DATE() |  |  |  |

