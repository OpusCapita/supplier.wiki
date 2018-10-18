# Entities

* [SupplierBankAccount](#supplierbankaccount)

## SupplierBankAccount
Supplier bank account.

##### Attributes

| Name | Type | Attributes | Description |
|------|:----:|:----------:|------------:|
| **id** | `INTEGER()` | `PK, AI` |  |
| supplierId | `STRING(50)` | `NN` | id of supplier having the bank account |
| accountNumber | `STRING(35)` | `-` | The International Bank Account Number (IBAN) |
| bankIdentificationCode | `STRING(15)` | `-` | Bank Identifier Code (BIC) |
| bankCountryKey | `STRING(2)` | `-` | The bank's country as in ISO 3166-1 alpha2 |
| bankCode | `STRING(12)` | `-` |  |
| bankName | `STRING(50)` | `-` | Name of bank |
| bankgiro | `STRING(30)` | `-` | Number which is part of Swedish bank account details |
| plusgiro | `STRING(30)` | `-` | Number which is part of Swedish bank account details |
| isrNumber | `STRING(11)` | `-` | A maximum 9-digit ISR party number under Swiss IBAN. Switzerland has special legal banking
      requirements such as to print ISR Payment Slip from sales Invoices. The ISR Payment Slip is an
      In-payment Slip with Reference Number (ISR or ESR in Swiss German) to facilitate customer to
      pay Invoice in Swiss Franc or in Euro in simple manner.
      References: https://www.six-group.com/interbank-clearing/dam/downloads/en/standardization/iso/swiss-recommendations/archives/swiss-usage-guide.pdf
      and https://advendio.atlassian.net/wiki/spaces/SO/pages/130195958/6.1.9+Generate+Swiss+ISR+Code+ESR+Code |
| createdOn | `DATE()` | `NN` |  |
| createdBy | `STRING(60)` | `NN` |  |
| changedOn | `DATE()` | `NN` |  |
| changedBy | `STRING(60)` | `NN` |  |
| extBankControlKey | `STRING(2)` | `-` |  |

