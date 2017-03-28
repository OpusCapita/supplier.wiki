# Entities

* [Certification](#certification)

## Certification

##### Attributes

| Name | Type | Attributes | Key Target | Description |
|------|:----:|:----------:|:----------:|------------:|
| certificationId | STRING(20) | PK, NN |  | internal identifier |
| certificationGroupId | STRING(20) | NN, FK |  [#certificationGroup](certificationgroup)(certificationGroupId)  | certification group id |
| description | STRING(50) |  |  | description |

