# Entities

* [SupplierCertification](#suppliercertification)

## SupplierCertification

##### Attributes

| Name | Type | Attributes | Key Target | Description |
|------|:----:|:----------:|:----------:|------------:|
| id | BIGINT() | PK, AI, NN |  | internal identifier |
| supplierId | STRING(30) | NN |  | supplier id |
| description | STRING(200) |  |  | description |
| issuedOn | DATE() |  |  | issued on |
| issuedBy | STRING(50) |  |  | issed by |
| validFrom | DATE() |  |  | valid from |
| validTo | DATE() |  |  | valid to |
| certificationId | STRING(20) | NN, FK |  [#Certification](certification)(certificationId)  | certification id |
| createdOn | DATE() | NN |  | created on |
| createdBy | STRING(60) | NN |  | created by |
| changedOn | DATE() | NN |  | changed on |
| changedBy | STRING(60) | NN |  | changed by |

