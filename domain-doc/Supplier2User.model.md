# Entities

* [Supplier2User](#supplier2user)

## Supplier2User
Supplier2User. This class is used to manage user access to supplier workflow

##### Attributes

| Name | Type | Attributes | Description |
|------|:----:|:----------:|------------:|
| **id** | `INTEGER()` | `PK, AI` | Unique identifier |
| supplierId | `STRING(50)` | `NN` | supplier Id of the supplier the user wants access to |
| userId | `STRING(50)` | `NN` | user Id of the user requesting access to supplier |
| status | `STRING(50)` | `NN, DEFAULT(requested)` | status of the access request. It can be requested, approved, or rejected |
| accessReason | `STRING(1000)` | `-` | reason why the user wants access to the supplier |
| createdOn | `DATE()` | `NN` |  |
| changedOn | `DATE()` | `NN` |  |

