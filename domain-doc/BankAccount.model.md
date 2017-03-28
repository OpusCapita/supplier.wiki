# Entities

* [BankAccount](#bankaccount)

## BankAccount

##### Attributes

| Name | Type | Attributes | Key Target | Description |
|------|:----:|:----------:|:----------:|------------:|
| id | BIGINT() | PK, AI, NN |  | internal identifier |
| ownerObjectType | STRING(200) |  |  | owner object type |
| ownerObjectId | STRING(200) | NN |  | owner object id |
| bankCode | STRING(12) |  |  | bank code |
| bankName | STRING(50) | NN |  | bank name |
| bankBranchCode | STRING(6) |  |  | bank branch code |
| countryId | STRING(2) |  |  | country id |
| city | STRING(50) |  |  | city |
| iban | STRING(43) | NN |  | IBAN - international bank account number |
| swiftCode | STRING(11) | NN |  | swift code - a standard format of Bank Identifier Codes (BIC) |
| type | STRING(30) |  |  | type |
| accountNo | STRING(12) |  |  | account number |
| currencyId | STRING(3) |  |  | currency id |
| createdOn | DATE() | NN |  | created on |
| createdBy | STRING(60) | NN |  | created by |
| changedOn | DATE() | NN |  | changed on |
| changedBy | STRING(60) | NN |  | changed by |

