# Supplier Service (supplier) API documentation version 1.0.0

---

## Suppliers
Work with `Supplier` objects.

### /suppliers

#### **GET**:
List of `Supplier` objects.

###### Query parameters

| Name | Type | Description | Required | Examples |
|:-----|:----:|:------------|:--------:|---------:|
| name | string | Limit the output to the suppliers with name contained in passed name. | false | ``` name=hardware ```  |
| id | string | Limits the output to the passed supplier ids. | false | ``` id=admin,foo,bar ```  |
| include | string | Additional, comma separated supplier associations to include. Existing associations are `addresses`, `contacts`, and `bankAccounts`. | false | ``` include=addresses,contacts ```  |
| vatIdentificationNo | string | Limit output to given VAT ID. | false | ``` vatIdentificationNo=DE136752020 ```  |
| globalLocationNo | string | Limit output to given global location number. | false | ``` globalLocationNo=1245678976543 ```  |
| electronicAddress | string | Limit output to given electronic address according to ISO6523 codes. See https://www.galaxygw.com/iso6523/ | false | ``` electronicAddress=9930:DE136752020 ```  |

### Response code: 200

#### SupplierArray (application/json) 

```
[{
  "id": "hard001",
  "name": "jCatalog",
  "parentId": "hwi",
  "hierarchyId": "car001|hwi",
  "foundedOn": "2015-10-04T22:00:00.000Z",
  "legalForm": "KG",
  "commercialRegisterNo": "MI651355",
  "cityOfRegistration": "Dortmund",
  "countryOfRegistration": "Germany",
  "taxIdentificationNo": "1234567",
  "vatIdentificationNo": null,
  "globalLocationNo": "123",
  "homePage": "http://jcatalog.com/",
  "dunsNo": null,
  "createdOn": "2016-02-19T10:45:26.000Z",
  "changedOn": "2016-02-19T10:45:26.000Z",
  "changedBy": "jcadmin",
  "createdBy": "jcadmin",
  "addresses": [],
  "contacts": [],
  "bankAccounts": []
}]
 ```

##### List of *items*:

| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| addresses | array | List of addresses assigned to supplier. | false |  |
| bankAccounts | array | List of bank accounts assigned to supplier. | false |  |
| changedBy | string |  | true |  |
| changedOn | string |  | true |  |
| cityOfRegistration | string | City where the company is registered. | true |  |
| commercialRegisterNo | string |  | true |  |
| contacts | array | List of contacts assigned to supplier. | false |  |
| countryOfRegistration | string | Country where company is registered. It should country iso code, e.g. DE for Germany. | true |  |
| createdBy | string |  | true |  |
| createdOn | string |  | true |  |
| currencyId | string | A supplier's default currency as in ISO 4217 ID of currency. | false |  |
| dunsNo | string | DUNS stands for 'Data Universal Numbering System'. It is a nine-digit number issued by D&B (Dun & Bradstreet) and assigned to each business location in the D&B database having a unique, separate, and distinct operation to businesses for the purpose of identifying them. | false |  |
| foundedOn | string |  | true |  |
| globalLocationNo | string | Global Location Number as given out by GS1 member organizations. First three digits is country code e.g. 400 - Germany | true |  |
| hierarchyId | string | Reflects the position of Supplier in hierarchy. | false |  |
| homePage | string | Company homepage url. | true |  |
| id | string | Internal identifier of tradingPartner (humanReadable, i.e. alphanumeric). Ideally we generate a proposal based on name field by stripping spaces and invalid special chars, if required append a number for uniqueness, e.g. OpusCapita Software GmbH -> opuscapitasoftwaregmbh | true |  |
| legalForm | string |  | true |  |
| managed | boolean | Boolean to identify if a supplier account is managed by a user or not. | false |  |
| name | string | The official name of the company as registered, e.g. OpusCapita Software GmbH | true |  |
| parentId | string | Parent supplier id of supplier. | false |  |
| supplierId | string | Deprecated | false |  |
| supplierName | string | Deprecated | false |  |
| taxIdentificationNo | string | A Tax Identification Number or TIN is an identifying number used for tax purposes in the United States. It may be assigned by the Social Security Administration or by the IRS (Internal Revenue Service.) | false |  |
| vatIdentificationNo | string | A value added tax identification number or VAT identification number (VATIN) is an identifier used in many countries, including the countries of the European Union, for value added tax purposes. VATIN uses a 2 digit prefix to denote country which in most cases is iso 639-1 alpha2 congruent. | false |  |

---
#### **POST**:
Adds a new supplier.

#### Supplier (application/json) 
Object representing a single supplier item.

```
{
  "name": "jCatalog",
  "parentId": "hwi",
  "foundedOn": "2015-10-04T22:00:00.000Z",
  "legalForm": "KG",
  "commercialRegisterNo": "MI651355",
  "cityOfRegistration": "Dortmund",
  "countryOfRegistration": "DE",
  "taxIdentificationNo": "1234567",
  "vatIdentificationNo": null,
  "globalLocationNo": "1233457895432",
  "homePage": "http://jcatalog.com/",
  "dunsNo": null,
  "currencyId": "EUR",
  "changedBy": "jcadmin",
  "createdBy": "jcadmin",
  "iban": "DE89370400440532000000"
}
 ```

##### *Supplier*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| parentId | string | Parent supplier id of supplier. | false |  |
| name | string | The official name of the company as registered, e.g. OpusCapita Software GmbH | true |  |
| supplierName | string | Deprecated | false |  |
| foundedOn | string |  | true |  |
| legalForm | string |  | true |  |
| commercialRegisterNo | string |  | true |  |
| cityOfRegistration | string | City where the company is registered. | true |  |
| countryOfRegistration | string | Country where company is registered. It should country iso code, e.g. DE for Germany. | true |  |
| taxIdentificationNo | string | A Tax Identification Number or TIN is an identifying number used for tax purposes in the United States. It may be assigned by the Social Security Administration or by the IRS (Internal Revenue Service.) | false |  |
| vatIdentificationNo | string | A value added tax identification number or VAT identification number (VATIN) is an identifier used in many countries, including the countries of the European Union, for value added tax purposes. VATIN uses a 2 digit prefix to denote country which in most cases is iso 639-1 alpha2 congruent. | false |  |
| globalLocationNo | string | Global Location Number as given out by GS1 member organizations. First three digits is country code e.g. 400 - Germany | true |  |
| homePage | string | Company homepage url. | true |  |
| dunsNo | string | Duns stands for 'Data Universal Numbering System'. It is a nine-digit number issued by D&B (Dun & Bradstreet) and assigned to each business location in the D&B database having a unique, separate, and distinct operation to businesses for the purpose of identifying them. | false |  |
| currencyId | string | A supplier's default currency as in ISO 4217 ID of currency. | false |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| iban | string | The International Bank Account Number (IBAN). | false |  |

### Response code: 200

#### Supplier (application/json) 
Object representing a single supplier item.

```
{
  "id": "hard001",
  "name": "jCatalog",
  "parentId": "hwi",
  "hierarchyId": "car001|hwi",
  "foundedOn": "2015-10-04T22:00:00.000Z",
  "legalForm": "KG",
  "commercialRegisterNo": "MI651355",
  "cityOfRegistration": "Dortmund",
  "countryOfRegistration": "DE",
  "taxIdentificationNo": "1234567",
  "vatIdentificationNo": null,
  "globalLocationNo": "123456789123",
  "homePage": "http://jcatalog.com/",
  "dunsNo": null,
  "currencyId": "EUR",
  "managed": true,
  "createdOn": "2016-02-19T10:45:26.000Z",
  "changedOn": "2016-02-19T10:45:26.000Z",
  "changedBy": "jcadmin",
  "createdBy": "jcadmin",
  "addresses": [],
  "contacts": [],
  "bankAccounts": []
}
 ```

##### *Supplier*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string | Internal identifier of tradingPartner (humanReadable, i.e. alphanumeric). Ideally we generate a proposal based on name field by stripping spaces and invalid special chars, if required append a number for uniqueness, e.g. OpusCapita Software GmbH -> opuscapitasoftwaregmbh | true |  |
| supplierId | string | Deprecated | false |  |
| parentId | string | Parent supplier id of supplier. | false |  |
| hierarchyId | string | Reflects the position of Supplier in hierarchy. | false |  |
| name | string | The official name of the company as registered, e.g. OpusCapita Software GmbH | true |  |
| supplierName | string | Deprecated | false |  |
| foundedOn | string |  | true |  |
| legalForm | string |  | true |  |
| commercialRegisterNo | string |  | true |  |
| cityOfRegistration | string | City where the company is registered. | true |  |
| countryOfRegistration | string | Country where company is registered. It should country iso code, e.g. DE for Germany. | true |  |
| taxIdentificationNo | string | A Tax Identification Number or TIN is an identifying number used for tax purposes in the United States. It may be assigned by the Social Security Administration or by the IRS (Internal Revenue Service.) | false |  |
| vatIdentificationNo | string | A value added tax identification number or VAT identification number (VATIN) is an identifier used in many countries, including the countries of the European Union, for value added tax purposes. VATIN uses a 2 digit prefix to denote country which in most cases is iso 639-1 alpha2 congruent. | false |  |
| globalLocationNo | string | Global Location Number as given out by GS1 member organizations. First three digits is country code e.g. 400 - Germany | true |  |
| homePage | string | Company homepage url. | true |  |
| dunsNo | string | DUNS stands for 'Data Universal Numbering System'. It is a nine-digit number issued by D&B (Dun & Bradstreet) and assigned to each business location in the D&B database having a unique, separate, and distinct operation to businesses for the purpose of identifying them. | false |  |
| currencyId | string | A supplier's default currency as in ISO 4217 ID of currency. | false |  |
| managed | boolean | Boolean to identify if a supplier account is managed by a user or not. | false |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| contacts | array | List of contacts assigned to supplier. | false |  |
| addresses | array | List of addresses assigned to supplier. | false |  |
| bankAccounts | array | List of bank accounts assigned to supplier. | false |  |

### Response code: 409
A supplier with the same id but different set of properties already exists.

---

### /suppliers/{id}

* **id**: Identifier of a supplier.
    * Type: string
    
    * Required: true

#### **GET**:
Single `Supplier` object.

###### Query parameters

| Name | Type | Description | Required | Examples |
|:-----|:----:|:------------|:--------:|---------:|
| include | string | Endpoint will return the included comma seperated models | false | ``` include=addresses ```  |

### Response code: 200

#### Supplier (application/json) 
Object representing a single supplier item.

```
{
  "id": "hard001",
  "name": "jCatalog",
  "parentId": "hwi",
  "hierarchyId": "car001|hwi",
  "foundedOn": "2015-10-04T22:00:00.000Z",
  "legalForm": "KG",
  "commercialRegisterNo": "MI651355",
  "cityOfRegistration": "Dortmund",
  "countryOfRegistration": "DE",
  "taxIdentificationNo": "1234567",
  "vatIdentificationNo": null,
  "globalLocationNo": "123456789123",
  "homePage": "http://jcatalog.com/",
  "dunsNo": null,
  "currencyId": "EUR",
  "managed": true,
  "createdOn": "2016-02-19T10:45:26.000Z",
  "changedOn": "2016-02-19T10:45:26.000Z",
  "changedBy": "jcadmin",
  "createdBy": "jcadmin",
  "addresses": [],
  "contacts": [],
  "bankAccounts": []
}
 ```

##### *Supplier*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string | Internal identifier of tradingPartner (humanReadable, i.e. alphanumeric). Ideally we generate a proposal based on name field by stripping spaces and invalid special chars, if required append a number for uniqueness, e.g. OpusCapita Software GmbH -> opuscapitasoftwaregmbh | true |  |
| supplierId | string | Deprecated | false |  |
| parentId | string | Parent supplier id of supplier. | false |  |
| hierarchyId | string | Reflects the position of Supplier in hierarchy. | false |  |
| name | string | The official name of the company as registered, e.g. OpusCapita Software GmbH | true |  |
| supplierName | string | Deprecated | false |  |
| foundedOn | string |  | true |  |
| legalForm | string |  | true |  |
| commercialRegisterNo | string |  | true |  |
| cityOfRegistration | string | City where the company is registered. | true |  |
| countryOfRegistration | string | Country where company is registered. It should country iso code, e.g. DE for Germany. | true |  |
| taxIdentificationNo | string | A Tax Identification Number or TIN is an identifying number used for tax purposes in the United States. It may be assigned by the Social Security Administration or by the IRS (Internal Revenue Service.) | false |  |
| vatIdentificationNo | string | A value added tax identification number or VAT identification number (VATIN) is an identifier used in many countries, including the countries of the European Union, for value added tax purposes. VATIN uses a 2 digit prefix to denote country which in most cases is iso 639-1 alpha2 congruent. | false |  |
| globalLocationNo | string | Global Location Number as given out by GS1 member organizations. First three digits is country code e.g. 400 - Germany | true |  |
| homePage | string | Company homepage url. | true |  |
| dunsNo | string | DUNS stands for 'Data Universal Numbering System'. It is a nine-digit number issued by D&B (Dun & Bradstreet) and assigned to each business location in the D&B database having a unique, separate, and distinct operation to businesses for the purpose of identifying them. | false |  |
| currencyId | string | A supplier's default currency as in ISO 4217 ID of currency. | false |  |
| managed | boolean | Boolean to identify if a supplier account is managed by a user or not. | false |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| contacts | array | List of contacts assigned to supplier. | false |  |
| addresses | array | List of addresses assigned to supplier. | false |  |
| bankAccounts | array | List of bank accounts assigned to supplier. | false |  |

---
#### **PUT**:
Updates a supplier.

#### Supplier (application/json) 
Object representing a single supplier item.

```
{
  "name": "jCatalog",
  "parentId": "hwi",
  "foundedOn": "2015-10-04T22:00:00.000Z",
  "legalForm": "KG",
  "commercialRegisterNo": "MI651355",
  "cityOfRegistration": "Dortmund",
  "countryOfRegistration": "DE",
  "taxIdentificationNo": "1234567",
  "vatIdentificationNo": null,
  "globalLocationNo": "1233457895432",
  "homePage": "http://jcatalog.com/",
  "dunsNo": null,
  "currencyId": "EUR",
  "changedBy": "jcadmin",
  "createdBy": "jcadmin",
  "iban": "DE89370400440532000000"
}
 ```

##### *Supplier*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| parentId | string | Parent supplier id of supplier. | false |  |
| name | string | The official name of the company as registered, e.g. OpusCapita Software GmbH | true |  |
| supplierName | string | Deprecated | false |  |
| foundedOn | string |  | true |  |
| legalForm | string |  | true |  |
| commercialRegisterNo | string |  | true |  |
| cityOfRegistration | string | City where the company is registered. | true |  |
| countryOfRegistration | string | Country where company is registered. It should country iso code, e.g. DE for Germany. | true |  |
| taxIdentificationNo | string | A Tax Identification Number or TIN is an identifying number used for tax purposes in the United States. It may be assigned by the Social Security Administration or by the IRS (Internal Revenue Service.) | false |  |
| vatIdentificationNo | string | A value added tax identification number or VAT identification number (VATIN) is an identifier used in many countries, including the countries of the European Union, for value added tax purposes. VATIN uses a 2 digit prefix to denote country which in most cases is iso 639-1 alpha2 congruent. | false |  |
| globalLocationNo | string | Global Location Number as given out by GS1 member organizations. First three digits is country code e.g. 400 - Germany | true |  |
| homePage | string | Company homepage url. | true |  |
| dunsNo | string | Duns stands for 'Data Universal Numbering System'. It is a nine-digit number issued by D&B (Dun & Bradstreet) and assigned to each business location in the D&B database having a unique, separate, and distinct operation to businesses for the purpose of identifying them. | false |  |
| currencyId | string | A supplier's default currency as in ISO 4217 ID of currency. | false |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| iban | string | The International Bank Account Number (IBAN). | false |  |

### Response code: 200

#### Supplier (application/json) 
Object representing a single supplier item.

```
{
  "id": "hard001",
  "name": "jCatalog",
  "parentId": "hwi",
  "hierarchyId": "car001|hwi",
  "foundedOn": "2015-10-04T22:00:00.000Z",
  "legalForm": "KG",
  "commercialRegisterNo": "MI651355",
  "cityOfRegistration": "Dortmund",
  "countryOfRegistration": "DE",
  "taxIdentificationNo": "1234567",
  "vatIdentificationNo": null,
  "globalLocationNo": "123456789123",
  "homePage": "http://jcatalog.com/",
  "dunsNo": null,
  "currencyId": "EUR",
  "managed": true,
  "createdOn": "2016-02-19T10:45:26.000Z",
  "changedOn": "2016-02-19T10:45:26.000Z",
  "changedBy": "jcadmin",
  "createdBy": "jcadmin",
  "addresses": [],
  "contacts": [],
  "bankAccounts": []
}
 ```

##### *Supplier*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string | Internal identifier of tradingPartner (humanReadable, i.e. alphanumeric). Ideally we generate a proposal based on name field by stripping spaces and invalid special chars, if required append a number for uniqueness, e.g. OpusCapita Software GmbH -> opuscapitasoftwaregmbh | true |  |
| supplierId | string | Deprecated | false |  |
| parentId | string | Parent supplier id of supplier. | false |  |
| hierarchyId | string | Reflects the position of Supplier in hierarchy. | false |  |
| name | string | The official name of the company as registered, e.g. OpusCapita Software GmbH | true |  |
| supplierName | string | Deprecated | false |  |
| foundedOn | string |  | true |  |
| legalForm | string |  | true |  |
| commercialRegisterNo | string |  | true |  |
| cityOfRegistration | string | City where the company is registered. | true |  |
| countryOfRegistration | string | Country where company is registered. It should country iso code, e.g. DE for Germany. | true |  |
| taxIdentificationNo | string | A Tax Identification Number or TIN is an identifying number used for tax purposes in the United States. It may be assigned by the Social Security Administration or by the IRS (Internal Revenue Service.) | false |  |
| vatIdentificationNo | string | A value added tax identification number or VAT identification number (VATIN) is an identifier used in many countries, including the countries of the European Union, for value added tax purposes. VATIN uses a 2 digit prefix to denote country which in most cases is iso 639-1 alpha2 congruent. | false |  |
| globalLocationNo | string | Global Location Number as given out by GS1 member organizations. First three digits is country code e.g. 400 - Germany | true |  |
| homePage | string | Company homepage url. | true |  |
| dunsNo | string | DUNS stands for 'Data Universal Numbering System'. It is a nine-digit number issued by D&B (Dun & Bradstreet) and assigned to each business location in the D&B database having a unique, separate, and distinct operation to businesses for the purpose of identifying them. | false |  |
| currencyId | string | A supplier's default currency as in ISO 4217 ID of currency. | false |  |
| managed | boolean | Boolean to identify if a supplier account is managed by a user or not. | false |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| contacts | array | List of contacts assigned to supplier. | false |  |
| addresses | array | List of addresses assigned to supplier. | false |  |
| bankAccounts | array | List of bank accounts assigned to supplier. | false |  |

### Response code: 403
Operation is not authorized

### Response code: 422
Inconsistent data

---

### /suppliers/{supplierId}/addresses

* **supplierId**: Identifier of a supplier.
    * Type: string
    
    * Required: true

#### **GET**:
Get all addresses assigned to the Supplier

### Response code: 200

#### SupplierAddressArray (application/json) 

```
[{
  "id":"53",
  "supplierId":"hard001",
  "name":"Central Office",
  "areaCode":null,
  "street1":"BV Borussia 09 e.V.",
  "state":null,
  "pobox":null,
  "poboxZipCode":null,
  "email":"jana.pape@jcatalog.com",
  "zipCode":"220100",
  "city":"Dortmund",
  "phoneNo":"+491234512345",
  "faxNo":null,
  "countryId":"DE",
  "changedBy":"jcadmin",
  "createdBy":"jcadmin",
  "createdOn":"2016-01-29T00:02:03.000Z",
  "changedOn":"2016-02-22T05:30:56.000Z"
}]
 ```

##### List of *items*:

| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| name | string |  | true |  |
| areaCode | string |  | false |  |
| street1 | string |  | true |  |
| street2 | string |  | false |  |
| street3 | string |  | false |  |
| state | string |  | false |  |
| pobox | string |  | false |  |
| poboxZipCode | string |  | false |  |
| email | string |  | false |  |
| zipCode | string |  | true |  |
| city | string |  | true |  |
| phoneNo | string |  | false |  |
| faxNo | string |  | false |  |
| countryId | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |

---
#### **POST**:
Insert Supplier to Address association

#### SupplierAddress (application/json) 
Object representing all addresses assigned to a given supplier.

```
{
  "id":"53",
  "supplierId":"hard001",
  "name":"Central Office",
  "areaCode":null,
  "street1":"BV Borussia 09 e.V.",
  "state":null,
  "pobox":null,
  "poboxZipCode":null,
  "email":"jana.pape@jcatalog.com",
  "zipCode":"220100",
  "city":"Dortmund",
  "phoneNo":"+491234512345",
  "faxNo":null,
  "countryId":"DE",
  "changedBy":"jcadmin",
  "createdBy":"jcadmin",
  "createdOn":"2016-01-29T00:02:03.000Z",
  "changedOn":"2016-02-22T05:30:56.000Z"
}
 ```

##### *SupplierAddress*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| name | string |  | true |  |
| areaCode | string |  | false |  |
| street1 | string |  | true |  |
| street2 | string |  | false |  |
| street3 | string |  | false |  |
| state | string |  | false |  |
| pobox | string |  | false |  |
| poboxZipCode | string |  | false |  |
| email | string |  | false |  |
| zipCode | string |  | true |  |
| city | string |  | true |  |
| phoneNo | string |  | false |  |
| faxNo | string |  | false |  |
| countryId | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |

### Response code: 200

#### SupplierAddress (application/json) 
Object representing all addresses assigned to a given supplier.

```
{
  "id":"53",
  "supplierId":"hard001",
  "name":"Central Office",
  "areaCode":null,
  "street1":"BV Borussia 09 e.V.",
  "state":null,
  "pobox":null,
  "poboxZipCode":null,
  "email":"jana.pape@jcatalog.com",
  "zipCode":"220100",
  "city":"Dortmund",
  "phoneNo":"+491234512345",
  "faxNo":null,
  "countryId":"DE",
  "changedBy":"jcadmin",
  "createdBy":"jcadmin",
  "createdOn":"2016-01-29T00:02:03.000Z",
  "changedOn":"2016-02-22T05:30:56.000Z"
}
 ```

##### *SupplierAddress*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| name | string |  | true |  |
| areaCode | string |  | false |  |
| street1 | string |  | true |  |
| street2 | string |  | false |  |
| street3 | string |  | false |  |
| state | string |  | false |  |
| pobox | string |  | false |  |
| poboxZipCode | string |  | false |  |
| email | string |  | false |  |
| zipCode | string |  | true |  |
| city | string |  | true |  |
| phoneNo | string |  | false |  |
| faxNo | string |  | false |  |
| countryId | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |

### Response code: 403
Operation is not authorized

### Response code: 422
Inconsistent data

---

### /suppliers/{supplierId}/addresses/{addressId}

* **supplierId**: Identifier of a supplier.
    * Type: string
    
    * Required: true

* **addressId**: Identifeir of supplier address
    * Type: number
    
    * Required: true

#### **GET**:
Get single `SupplierAddress` object assigned to the Supplier

### Response code: 200

#### SupplierAddress (application/json) 
Object representing all addresses assigned to a given supplier.

```
{
  "id":"53",
  "supplierId":"hard001",
  "name":"Central Office",
  "areaCode":null,
  "street1":"BV Borussia 09 e.V.",
  "state":null,
  "pobox":null,
  "poboxZipCode":null,
  "email":"jana.pape@jcatalog.com",
  "zipCode":"220100",
  "city":"Dortmund",
  "phoneNo":"+491234512345",
  "faxNo":null,
  "countryId":"DE",
  "changedBy":"jcadmin",
  "createdBy":"jcadmin",
  "createdOn":"2016-01-29T00:02:03.000Z",
  "changedOn":"2016-02-22T05:30:56.000Z"
}
 ```

##### *SupplierAddress*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| name | string |  | true |  |
| areaCode | string |  | false |  |
| street1 | string |  | true |  |
| street2 | string |  | false |  |
| street3 | string |  | false |  |
| state | string |  | false |  |
| pobox | string |  | false |  |
| poboxZipCode | string |  | false |  |
| email | string |  | false |  |
| zipCode | string |  | true |  |
| city | string |  | true |  |
| phoneNo | string |  | false |  |
| faxNo | string |  | false |  |
| countryId | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |

---
#### **PUT**:
Update Supplier to Address association

#### SupplierAddress (application/json) 
Object representing all addresses assigned to a given supplier.

```
{
  "id":"53",
  "supplierId":"hard001",
  "name":"Central Office",
  "areaCode":null,
  "street1":"BV Borussia 09 e.V.",
  "state":null,
  "pobox":null,
  "poboxZipCode":null,
  "email":"jana.pape@jcatalog.com",
  "zipCode":"220100",
  "city":"Dortmund",
  "phoneNo":"+491234512345",
  "faxNo":null,
  "countryId":"DE",
  "changedBy":"jcadmin",
  "createdBy":"jcadmin",
  "createdOn":"2016-01-29T00:02:03.000Z",
  "changedOn":"2016-02-22T05:30:56.000Z"
}
 ```

##### *SupplierAddress*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| name | string |  | true |  |
| areaCode | string |  | false |  |
| street1 | string |  | true |  |
| street2 | string |  | false |  |
| street3 | string |  | false |  |
| state | string |  | false |  |
| pobox | string |  | false |  |
| poboxZipCode | string |  | false |  |
| email | string |  | false |  |
| zipCode | string |  | true |  |
| city | string |  | true |  |
| phoneNo | string |  | false |  |
| faxNo | string |  | false |  |
| countryId | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |

### Response code: 200

#### SupplierAddress (application/json) 
Object representing all addresses assigned to a given supplier.

```
{
  "id":"53",
  "supplierId":"hard001",
  "name":"Central Office",
  "areaCode":null,
  "street1":"BV Borussia 09 e.V.",
  "state":null,
  "pobox":null,
  "poboxZipCode":null,
  "email":"jana.pape@jcatalog.com",
  "zipCode":"220100",
  "city":"Dortmund",
  "phoneNo":"+491234512345",
  "faxNo":null,
  "countryId":"DE",
  "changedBy":"jcadmin",
  "createdBy":"jcadmin",
  "createdOn":"2016-01-29T00:02:03.000Z",
  "changedOn":"2016-02-22T05:30:56.000Z"
}
 ```

##### *SupplierAddress*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| name | string |  | true |  |
| areaCode | string |  | false |  |
| street1 | string |  | true |  |
| street2 | string |  | false |  |
| street3 | string |  | false |  |
| state | string |  | false |  |
| pobox | string |  | false |  |
| poboxZipCode | string |  | false |  |
| email | string |  | false |  |
| zipCode | string |  | true |  |
| city | string |  | true |  |
| phoneNo | string |  | false |  |
| faxNo | string |  | false |  |
| countryId | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |

### Response code: 409
A supplier with the same supplierId but different set of properties already exists.

---
#### **DELETE**:
Delete SupplierAddress association

### Response code: 200

#### application/json (application/json) 

##### *application/json*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|

### Response code: 403
Operation is not authorized

### Response code: 422
Inconsistent data

---

### /suppliers/{supplierId}/contacts

* **supplierId**: Identifier of a supplier.
    * Type: string
    
    * Required: true

#### **GET**:
Get all contacts assigned to the Supplier

### Response code: 200

#### SupplierContactsArray (application/json) 

```
[{
  "id": "54",
  "contactType": "Sales",
  "department":"sales",
  "title": "Mr",
  "firstName": "Max",
  "lastName": "Mustermann",
  "email": "dirk.fischbach@jcatalog.com",
  "phone": "0136/456789",
  "supplierId": "hard001",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}]
 ```

##### List of *items*:

| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| title | string |  | true |  |
| contactType | string |  | true |  |
| firstName | string |  | true |  |
| lastName | string |  | true |  |
| email | string |  | false |  |
| phone | string |  | false |  |
| mobile | string |  | false |  |
| department | string |  | false |  |
| fax | string |  | false |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |

---
#### **POST**:
Insert new Contact association fro Supplier

#### SupplierContact (application/json) 
Object representing all contacts associated with a given supplier.

```
{
  "id": "54",
  "contactType": "Sales",
  "department":"sales",
  "title": "Mr",
  "firstName": "Max",
  "lastName": "Mustermann",
  "email": "dirk.fischbach@jcatalog.com",
  "phone": "0136/456789",
  "supplierId": "hard001",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}
 ```

##### *SupplierContact*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| title | string |  | true |  |
| contactType | string |  | true |  |
| firstName | string |  | true |  |
| lastName | string |  | true |  |
| email | string |  | false |  |
| phone | string |  | false |  |
| mobile | string |  | false |  |
| department | string |  | false |  |
| fax | string |  | false |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |

### Response code: 200

#### SupplierContact (application/json) 
Object representing all contacts associated with a given supplier.

```
{
  "id": "54",
  "contactType": "Sales",
  "department":"sales",
  "title": "Mr",
  "firstName": "Max",
  "lastName": "Mustermann",
  "email": "dirk.fischbach@jcatalog.com",
  "phone": "0136/456789",
  "supplierId": "hard001",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}
 ```

##### *SupplierContact*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| title | string |  | true |  |
| contactType | string |  | true |  |
| firstName | string |  | true |  |
| lastName | string |  | true |  |
| email | string |  | false |  |
| phone | string |  | false |  |
| mobile | string |  | false |  |
| department | string |  | false |  |
| fax | string |  | false |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |

### Response code: 403
Operation is not authorized

### Response code: 422
Inconsistent data

---

### /suppliers/{supplierId}/contacts/{contactId}

* **supplierId**: Identifier of a supplier.
    * Type: string
    
    * Required: true

* **contactId**: Identifier of Supplier to Contact association
    * Type: string
    
    * Required: true

#### **GET**:
Get single `SupplierContact` object assigned to the Supplier

### Response code: 200

#### SupplierContact (application/json) 
Object representing all contacts associated with a given supplier.

```
{
  "id": "54",
  "contactType": "Sales",
  "department":"sales",
  "title": "Mr",
  "firstName": "Max",
  "lastName": "Mustermann",
  "email": "dirk.fischbach@jcatalog.com",
  "phone": "0136/456789",
  "supplierId": "hard001",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}
 ```

##### *SupplierContact*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| title | string |  | true |  |
| contactType | string |  | true |  |
| firstName | string |  | true |  |
| lastName | string |  | true |  |
| email | string |  | false |  |
| phone | string |  | false |  |
| mobile | string |  | false |  |
| department | string |  | false |  |
| fax | string |  | false |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |

---
#### **PUT**:
Update SupplierContact association body

### Response code: 200

#### SupplierContact (application/json) 
Object representing all contacts associated with a given supplier.

```
{
  "id": "54",
  "contactType": "Sales",
  "department":"sales",
  "title": "Mr",
  "firstName": "Max",
  "lastName": "Mustermann",
  "email": "dirk.fischbach@jcatalog.com",
  "phone": "0136/456789",
  "supplierId": "hard001",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}
 ```

##### *SupplierContact*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| title | string |  | true |  |
| contactType | string |  | true |  |
| firstName | string |  | true |  |
| lastName | string |  | true |  |
| email | string |  | false |  |
| phone | string |  | false |  |
| mobile | string |  | false |  |
| department | string |  | false |  |
| fax | string |  | false |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |

### Response code: 409
A supplier with the same supplierId but different set of properties already exists.

---
#### **DELETE**:
Delete SupplierContact association

### Response code: 200

#### application/json (application/json) 

##### *application/json*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|

### Response code: 403
Operation is not authorized

### Response code: 422
Inconsistent data

---

### /suppliers/{supplierId}/bank_accounts

* **supplierId**: Identifier of a supplier.
    * Type: string
    
    * Required: true

#### **GET**:
Get all bank accounts assigned to the Supplier

### Response code: 200

#### SupplierBankAccountArray (application/json) 

```
[{
  "id": 34,
  "bankIdentificationCode": "DEDSLTJXXXX",
  "accountNumber": "DE89370400440532013000",
  "bankName": "Deutsche Bank",
  "bankCode": "423",
  "extBankControlKey": "35",
  "bankCountryKey": "DE",
  "supplierId": "hard001",
  "isrNumber": "890394876",
  "bankgiro": "223298",
  "plusgiro": "232344",
  "createdOn": "2017-06-16 08:10:42",
  "changedOn": "2017-06-16 08:10:42",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}]
 ```

##### List of *items*:

| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | integer |  | true |  |
| supplierId | string |  | true |  |
| accountNumber | string | The International Bank Account Number (IBAN). | false |  |
| bankIdentificationCode | string | Bank Identifier Code (BIC). | false |  |
| bankCountryKey | string | The bank's country as in ISO 3166-1 alpha2. | true |  |
| extBankControlKey | string |  | false |  |
| bankCode | string |  | false |  |
| bankName | string |  | true |  |
| isrNumber | string | A 9-digit ISR party number under Swiss IBAN. | false |  |
| plusgiro | string | Number which is part of Swedish bank account details. | false |  |
| bankgiro | string | Number which is part of Swedish bank account details. | false |  |
| createdBy | string |  | true |  |
| changedBy | string |  | true |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |

---
#### **POST**:
Insert Bank Account to Supplier

#### SupplierBankAccount (application/json) 
Object representing all bank accounts assigned to a given supplier.

```
{
  "id": 65,
  "bankIdentificationCode": "DEDSLTJXXXX",
  "accountNumber": "DE89370400440532013000",
  "bankName": "Deutsche Bank",
  "bankCode": "423",
  "extBankControlKey": "35",
  "bankCountryKey": "DE",
  "supplierId": "hard001",
  "isrNumber": "890394876",
  "bankgiro": "223298",
  "plusgiro": "232344",
  "createdOn": "2017-06-16 08:10:42",
  "changedOn": "2017-06-16 08:10:42",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}
 ```

##### *SupplierBankAccount*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | integer |  | true |  |
| supplierId | string |  | true |  |
| accountNumber | string | The International Bank Account Number (IBAN). | false |  |
| bankIdentificationCode | string | Bank Identifier Code (BIC). | false |  |
| bankCountryKey | string | The bank's country as in ISO 3166-1 alpha2. | true |  |
| extBankControlKey | string |  | false |  |
| bankCode | string |  | false |  |
| bankName | string |  | true |  |
| isrNumber | string | A 9-digit ISR party number under Swiss IBAN. | false |  |
| plusgiro | string | Number which is part of Swedish bank account details. | false |  |
| bankgiro | string | Number which is part of Swedish bank account details. | false |  |
| createdBy | string |  | true |  |
| changedBy | string |  | true |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |

### Response code: 200

#### SupplierBankAccount (application/json) 
Object representing all bank accounts assigned to a given supplier.

```
{
  "id": 65,
  "bankIdentificationCode": "DEDSLTJXXXX",
  "accountNumber": "DE89370400440532013000",
  "bankName": "Deutsche Bank",
  "bankCode": "423",
  "extBankControlKey": "35",
  "bankCountryKey": "DE",
  "supplierId": "hard001",
  "isrNumber": "890394876",
  "bankgiro": "223298",
  "plusgiro": "232344",
  "createdOn": "2017-06-16 08:10:42",
  "changedOn": "2017-06-16 08:10:42",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}
 ```

##### *SupplierBankAccount*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | integer |  | true |  |
| supplierId | string |  | true |  |
| accountNumber | string | The International Bank Account Number (IBAN). | false |  |
| bankIdentificationCode | string | Bank Identifier Code (BIC). | false |  |
| bankCountryKey | string | The bank's country as in ISO 3166-1 alpha2. | true |  |
| extBankControlKey | string |  | false |  |
| bankCode | string |  | false |  |
| bankName | string |  | true |  |
| isrNumber | string | A 9-digit ISR party number under Swiss IBAN. | false |  |
| plusgiro | string | Number which is part of Swedish bank account details. | false |  |
| bankgiro | string | Number which is part of Swedish bank account details. | false |  |
| createdBy | string |  | true |  |
| changedBy | string |  | true |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |

### Response code: 403
Operation is not authorized

### Response code: 422
Inconsistent data

---

### /suppliers/{supplierId}/bank_accounts/{bankAccountId}

* **supplierId**: Identifier of a supplier.
    * Type: string
    
    * Required: true

* **bankAccountId**: Identifier of supplier bank account
    * Type: string
    
    * Required: true

#### **GET**:
Get single `SupplierBankAccount` object assigned to the Supplier

### Response code: 200

#### SupplierBankAccount (application/json) 
Object representing all bank accounts assigned to a given supplier.

```
{
  "id": 65,
  "bankIdentificationCode": "DEDSLTJXXXX",
  "accountNumber": "DE89370400440532013000",
  "bankName": "Deutsche Bank",
  "bankCode": "423",
  "extBankControlKey": "35",
  "bankCountryKey": "DE",
  "supplierId": "hard001",
  "isrNumber": "890394876",
  "bankgiro": "223298",
  "plusgiro": "232344",
  "createdOn": "2017-06-16 08:10:42",
  "changedOn": "2017-06-16 08:10:42",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}
 ```

##### *SupplierBankAccount*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | integer |  | true |  |
| supplierId | string |  | true |  |
| accountNumber | string | The International Bank Account Number (IBAN). | false |  |
| bankIdentificationCode | string | Bank Identifier Code (BIC). | false |  |
| bankCountryKey | string | The bank's country as in ISO 3166-1 alpha2. | true |  |
| extBankControlKey | string |  | false |  |
| bankCode | string |  | false |  |
| bankName | string |  | true |  |
| isrNumber | string | A 9-digit ISR party number under Swiss IBAN. | false |  |
| plusgiro | string | Number which is part of Swedish bank account details. | false |  |
| bankgiro | string | Number which is part of Swedish bank account details. | false |  |
| createdBy | string |  | true |  |
| changedBy | string |  | true |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |

---
#### **PUT**:
Update Supplier to Address association

#### SupplierBankAccount (application/json) 
Object representing all bank accounts assigned to a given supplier.

```
{
  "id": 65,
  "bankIdentificationCode": "DEDSLTJXXXX",
  "accountNumber": "DE89370400440532013000",
  "bankName": "Deutsche Bank",
  "bankCode": "423",
  "extBankControlKey": "35",
  "bankCountryKey": "DE",
  "supplierId": "hard001",
  "isrNumber": "890394876",
  "bankgiro": "223298",
  "plusgiro": "232344",
  "createdOn": "2017-06-16 08:10:42",
  "changedOn": "2017-06-16 08:10:42",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}
 ```

##### *SupplierBankAccount*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | integer |  | true |  |
| supplierId | string |  | true |  |
| accountNumber | string | The International Bank Account Number (IBAN). | false |  |
| bankIdentificationCode | string | Bank Identifier Code (BIC). | false |  |
| bankCountryKey | string | The bank's country as in ISO 3166-1 alpha2. | true |  |
| extBankControlKey | string |  | false |  |
| bankCode | string |  | false |  |
| bankName | string |  | true |  |
| isrNumber | string | A 9-digit ISR party number under Swiss IBAN. | false |  |
| plusgiro | string | Number which is part of Swedish bank account details. | false |  |
| bankgiro | string | Number which is part of Swedish bank account details. | false |  |
| createdBy | string |  | true |  |
| changedBy | string |  | true |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |

### Response code: 200

#### SupplierBankAccount (application/json) 
Object representing all bank accounts assigned to a given supplier.

```
{
  "id": 65,
  "bankIdentificationCode": "DEDSLTJXXXX",
  "accountNumber": "DE89370400440532013000",
  "bankName": "Deutsche Bank",
  "bankCode": "423",
  "extBankControlKey": "35",
  "bankCountryKey": "DE",
  "supplierId": "hard001",
  "isrNumber": "890394876",
  "bankgiro": "223298",
  "plusgiro": "232344",
  "createdOn": "2017-06-16 08:10:42",
  "changedOn": "2017-06-16 08:10:42",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}
 ```

##### *SupplierBankAccount*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | integer |  | true |  |
| supplierId | string |  | true |  |
| accountNumber | string | The International Bank Account Number (IBAN). | false |  |
| bankIdentificationCode | string | Bank Identifier Code (BIC). | false |  |
| bankCountryKey | string | The bank's country as in ISO 3166-1 alpha2. | true |  |
| extBankControlKey | string |  | false |  |
| bankCode | string |  | false |  |
| bankName | string |  | true |  |
| isrNumber | string | A 9-digit ISR party number under Swiss IBAN. | false |  |
| plusgiro | string | Number which is part of Swedish bank account details. | false |  |
| bankgiro | string | Number which is part of Swedish bank account details. | false |  |
| createdBy | string |  | true |  |
| changedBy | string |  | true |  |
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |

### Response code: 409
A supplier with the same supplierId but different set of properties already exists.

---
#### **DELETE**:
Delete SupplierBankAccount association

### Response code: 200

#### application/json (application/json) 

##### *application/json*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|

### Response code: 403
Operation is not authorized

### Response code: 422
Inconsistent data

---

### /suppliers/{supplierId}/profile_strength

* **supplierId**: Identifier of a supplier.
    * Type: string
    
    * Required: true

#### **GET**:
Get supplier profile strength. It's a percentage value - integer between 0 and 100.

### Response code: 200

#### application/json (application/json) 

##### *application/json*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|

---

