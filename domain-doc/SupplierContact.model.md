# Entities

* [SupplierContact](#suppliercontact)

## SupplierContact
SupplierContact - Contact information for a supplier.

##### Attributes

| Name | Type | Attributes | Description |
|------|:----:|:----------:|------------:|
| **id** | `STRING(50)` | `PK, NN` | Unique identifier |
| title | `STRING(20)` | `-` |  |
| contactType | `STRING(10)` | `-` |  |
| firstName | `STRING(100)` | `NN` |  |
| lastName | `STRING(100)` | `NN` |  |
| email | `STRING(100)` | `NN` |  |
| phone | `STRING(20)` | `-` |  |
| mobile | `STRING(20)` | `-` |  |
| department | `STRING(100)` | `-` |  |
| fax | `STRING(20)` | `-` |  |
| supplierId | `STRING(30)` | `-` |  |
| isLinkedToUser | `BOOLEAN()` | `-` |  |
| changedBy | `STRING(60)` | `-` |  |
| createdBy | `STRING(60)` | `-` |  |
| createdOn | `DATE()` | `NN` |  |
| changedOn | `DATE()` | `NN` |  |

