# Entities

* [SupplierBankAccount](#supplierbankaccount)

## SupplierBankAccount
Supplier bank account.

##### Attributes

| Name | Type | Attributes | Key Target | Description |
|------|:----:|:----------:|:----------:|------------:|
| id | INTEGER() | PK, AI |  |  |
| supplierId | STRING(50) | NN |  |  |
| accountNumber | STRING(35) | NN |  | The International Bank Account Number (IBAN) |
| bankIdentificationCode | STRING(15) |  |  | Bank Identifier Code (BIC) |
| swiftCode | STRING(11) |  |  | Society for Worldwide Interbank Financial Telecommunication (SWIFT) Code. Same as BIC |
| bankCountryKey | STRING(2) |  |  | The bank's country as in ISO 3166-1 alpha2 |
| bankCode | STRING(12) |  |  |  |
| bankName | STRING(50) |  |  |  |
| bankgiro | STRING(30) |  |  | Number which is part of Swedish bank account details |
| plusgiro | STRING(30) |  |  | Number which is part of Swedish bank account details |
| isrNumber | STRING(9) |  |  | A 9-digit ISR party number under Swiss IBAN |
| createdOn | DATE() | NN |  |  |
| createdBy | STRING(60) | NN |  |  |
| changedOn | DATE() | NN |  |  |
| changedBy | STRING(60) | NN |  |  |
| extBankControlKey | STRING(2) |  |  |  |

