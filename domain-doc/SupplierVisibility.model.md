# Entities

* [SupplierVisibility](#suppliervisibility)

## SupplierVisibility
SupplierVisibility.

##### Attributes

| Name | Type | Attributes | Key Target | Description |
|------|:----:|:----------:|:----------:|------------:|
| id | INTEGER() | PK, AI |  | Unique identifier |
| supplierId | STRING(30) | NN |  |  |
| contacts | STRING(50) | NN, DEFAULT(public) |  |  |
| bankAccounts | STRING(50) | NN, DEFAULT(public) |  |  |
| createdOn | DATE() | NN |  |  |
| changedOn | DATE() | NN |  |  |

