# Entities

* [Supplier](#supplier)

## Supplier
Supplier - organization that provides Products to buyers.

##### Attributes

| Name | Type | Attributes | Key Target | Description |
|------|:----:|:----------:|:----------:|------------:|
| id | STRING(30) | PK, NN |  | Unique identifier |
| supplierId | VIRTUAL() |  |  |  |
| name | STRING(100) | NN |  |  |
| supplierName | VIRTUAL() |  |  |  |
| foundedOn | DATE() |  |  |  |
| legalForm | STRING(250) |  |  |  |
| commercialRegisterNo | STRING(250) |  |  |  |
| cityOfRegistration | STRING(250) | NN |  | A supplier's city of registration |
| countryOfRegistration | STRING(250) | NN |  | A supplier's country of registration as in ISO 3166-1 alpha2 |
| taxIdentificationNo | STRING(250) |  |  | A Tax Identification Number or TIN |
| vatIdentificationNo | STRING(250) |  |  | A value added tax identification number or VAT identification number (VATIN) |
| globalLocationNo | STRING(250) |  |  |  |
| homePage | STRING(250) |  |  | Company homepage url |
| role | STRING(25) | NN |  |  |
| dunsNo | STRING(250) |  |  | Duns stands for 'Data Universal Numbering System'. It is a nine-digit number issued by D&B (Dun & Bradstreet) and assigned to each business location in the D&B database |
| status | STRING(100) |  |  |  |
| noVatReason | STRING(500) |  |  |  |
| rejectionReason | STRING(2000) |  |  |  |
| changedBy | STRING(60) |  |  |  |
| createdBy | STRING(60) |  |  |  |
| createdOn | DATE() |  |  |  |
| changedOn | DATE() |  |  |  |

