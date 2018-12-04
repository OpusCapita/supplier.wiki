# Entities

* [Supplier](#supplier)

## Supplier
Supplier - organization that provides Products to buyers.

##### Attributes

| Name | Type | Attributes | Description |
|------|:----:|:----------:|------------:|
| **id** | `STRING(30)` | `PK, NN` | Unique identifier. It is generated based on name field by stripping spaces and invalid special chars and if required, a number is appended for uniqueness, e.g. OpusCapita Software GmbH -> OpuscapitaSoftwareGmbh |
| supplierId | `VIRTUAL()` | `-` | Deprecated. Same as id. |
| parentId | `STRING(30)` | `-` | supplier id of parent company |
| hierarchyId | `STRING(900)` | `-` | supplier ids of all parent companies in descending order, seperated by pipe special character |
| name | `STRING(100)` | `NN` | Company name |
| supplierName | `VIRTUAL()` | `-` | Deprecated. Same as name. |
| foundedOn | `DATE()` | `-` | Date of establishment |
| legalForm | `STRING(250)` | `-` | company legal form. E.g. Gmbh, AG for Germany |
| commercialRegisterNo | `STRING(250)` | `-` | Companies are usually registered officially into a commercial register or trading register. The actual rules differ by country but generally allow to uniquely identify a company and inspect some of the related information in a public register. |
| cityOfRegistration | `STRING(250)` | `NN` | A supplier's city of registration |
| countryOfRegistration | `STRING(250)` | `NN` | A supplier's country of registration as in ISO 3166-1 alpha2 |
| currencyId | `STRING(3)` | `-` | A supplier's default currency as in ISO 4217 ID of currency |
| taxIdentificationNo | `STRING(250)` | `-` | A Tax Identification Number or TIN |
| vatIdentificationNo | `STRING(250)` | `-` | A value added tax identification number or VAT identification number (VATIN) |
| globalLocationNo | `STRING(250)` | `-` | A Global Location Number (GLN) is a unique number that is assigned to locations to enable them to be identified uniquely worldwide. See https://en.wikipedia.org/wiki/Global_Location_Number |
| homePage | `STRING(250)` | `-` | Company homepage url |
| role | `STRING(25)` | `NN` |  |
| dunsNo | `STRING(250)` | `-` | Duns stands for 'Data Universal Numbering System'. It is a nine-digit number issued by D&B (Dun & Bradstreet) and assigned to each business location in the D&B database |
| ovtNo | `STRING(250)` | `-` | The Finnish Party Identification number (OVT-number) is a 12-17 digit number and it is generated from Business ID. |
| status | `STRING(100)` | `-` |  |
| noVatReason | `STRING(500)` | `-` | Reason for not having a VATID |
| rejectionReason | `STRING(2000)` | `-` |  |
| subEntityCode | `STRING(30)` | `-` | Code used to identify child companies. Should be used if the child companies have the same VATID |
| managed | `BOOLEAN()` | `DEFAULT(true)` | Boolean used to identify if a supplier account is managed by a user or not. |
| changedBy | `STRING(60)` | `-` |  |
| createdBy | `STRING(60)` | `-` |  |
| createdOn | `DATE()` | `-` |  |
| changedOn | `DATE()` | `-` |  |

