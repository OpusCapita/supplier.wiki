# Entities

* [SupplierAddress](#supplieraddress)

## SupplierAddress
SupplierAddress - Address information for a supplier.

##### Attributes

| Name | Type | Attributes | Description |
|------|:----:|:----------:|------------:|
| **id** | `INTEGER()` | `PK, AI` | Unique identifier |
| supplierId | `STRING(50)` | `NN` |  |
| type | `STRING(10)` | `NN, DEFAULT(default)` |  |
| name | `STRING(100)` | `-` |  |
| street1 | `STRING(50)` | `-` |  |
| street2 | `STRING(100)` | `-` |  |
| street3 | `STRING(100)` | `-` |  |
| zipCode | `STRING(10)` | `-` |  |
| city | `STRING(50)` | `-` |  |
| poboxZipCode | `STRING(10)` | `-` |  |
| pobox | `STRING(10)` | `-` |  |
| areaCode | `STRING(10)` | `-` |  |
| phoneNo | `STRING(50)` | `-` |  |
| faxNo | `STRING(50)` | `-` |  |
| email | `STRING(1024)` | `-` |  |
| corporateURL | `STRING(1024)` | `-` |  |
| numOfEmployees | `INTEGER()` | `-` |  |
| countryId | `STRING(2)` | `-` |  |
| state | `STRING(50)` | `-` |  |
| changedBy | `STRING(60)` | `-` |  |
| createdBy | `STRING(60)` | `-` |  |
| createdOn | `DATE()` | `-` |  |
| changedOn | `DATE()` | `-` |  |

