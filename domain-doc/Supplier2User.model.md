# Entities

* [Supplier2User](#supplier2user)

## Supplier2User
Supplier2User.

##### Attributes

| Name | Type | Attributes | Key Target | Description |
|------|:----:|:----------:|:----------:|------------:|
| id | INTEGER() | PK, AI |  | Unique identifier |
| supplierId | STRING(50) | NN |  |  |
| userId | STRING(50) | NN |  |  |
| status | STRING(50) | NN, DEFAULT(requested) |  |  |
| accessReason | STRING(1000) |  |  |  |
| createdOn | DATE() | NN |  |  |
| changedOn | DATE() | NN |  |  |

