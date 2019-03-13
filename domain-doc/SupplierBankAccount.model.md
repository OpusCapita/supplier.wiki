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
| bankCountryKey | `STRING(2)` | `-` | Bank Country Key. It specifies the country in which the bank is located, as in ISO 3166-1 alpha2. E.g. DE for Germany. |
| bankCode | `STRING(12)` | `-` | The bank code is a code assigned by a central bank, a bank supervisory body or a Bankers Association in a country to all its licensed member banks or financial institutions. See https://en.wikipedia.org/wiki/Bank_code |
| bankName | `STRING(50)` | `-` | Name of bank |
| bankgiro | `STRING(30)` | `-` | The Bankgiro works with bankgiro number, which is an alias for a bank account. The Bankgiro offers structured remittance information. Creditor will be advised by his bank electronically and can enter the structured information for automatic reconciliation of his ledger. By issuing invoices with a Bankgiro number it is possible to pay the invoices for the payer and possible for the beneficiary to receive all the payments electronically and automatically reconcile the account receivables. See https://www.bankgirot.se/en/services/incoming-payments/bankgiro-number/ |
| plusgiro | `STRING(30)` | `-` | PlusGirot is a credit transfer function, which is part of Nordea, and used for mediating payments between accounts held by companies and individuals. The Plusgiro works with Plusgiro numbers, which are an address and a bank account in Nordea. By issuing invoices with a Plusgiro number it is possible to pay the invoices for the payer and possible for the beneficiary to receive all the payments electronically and reconcile the account receivables. |
| isrNumber | `STRING(11)` | `-` | A maximum 9-digit ISR party number under Swiss IBAN. Switzerland has special legal banking requirements such as to print ISR Payment Slip from sales Invoices. The ISR Payment Slip is an In-payment Slip with Reference Number (ISR or ESR in Swiss German) to facilitate customer to pay Invoice in Swiss Franc or in Euro in simple manner. References: https://www.six-group.com/interbank-clearing/dam/downloads/en/standardization/iso/swiss-recommendations/archives/swiss-usage-guide.pdf and https://advendio.atlassian.net/wiki/spaces/SO/pages/130195958/6.1.9+Generate+Swiss+ISR+Code+ESR+Code |
| createdOn | `DATE()` | `NN` |  |
| createdBy | `STRING(60)` | `NN` |  |
| changedOn | `DATE()` | `NN` |  |
| changedBy | `STRING(60)` | `NN` |  |
| extBankControlKey | `STRING(2)` | `-` | External bank control key. It is the first two digits of the bank account number (IBAN). |

