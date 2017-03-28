# Entities

* [SupplierFinancials](#supplierfinancials)

## SupplierFinancials

##### Attributes

| Name | Type | Attributes | Key Target | Description |
|------|:----:|:----------:|:----------:|------------:|
| id | BIGINT() | PK, AI, NN |  | internal identifier |
| supplierId | STRING(30) | NN |  | supplier id |
| year | DATE() |  |  | year |
| noOfEmployees | INTEGER() |  |  | number of employees |
| noOfEmployeesDetails | STRING(200) |  |  | number of employees details |
| customerDetails | STRING(200) |  |  | customer details |
| currencyId | STRING(3) |  |  | currency Id |
| revenue | DECIMAL() |  |  | revenue |
| revenueDetails | STRING() |  |  | revenue details |
| profit | DECIMAL() |  |  | profit |
| capitalAssets | DECIMAL() |  |  | capital assets |
| floatingAssets | DECIMAL() |  |  | floating assets |
| totalAssets | DECIMAL() |  |  | total assets |
| equity | DECIMAL() |  |  | equity |
| debt | DECIMAL() |  |  | debt |
| shareholders | STRING() |  |  | shareholders |
| ratedByInstitute | STRING(20) |  |  | rated by institute |
| ratedFinancialStanding | STRING(10) |  |  | rated financial standing |
| commentary | STRING() |  |  | commentary |
| createdOn | DATE() | NN |  | created on |
| createdBy | STRING(60) | NN |  | created by |
| changedOn | DATE() | NN |  | changed on |
| changedBy | STRING(60) | NN |  | changed by |

