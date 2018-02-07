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
| supplierName | string | Limit the output to the suppliers with name contained passed supplierName. | false | ``` supplierName=hardware ```  |
| supplierId | string | Limits the output to the passed supplierIds. | false | ``` supplierId=ocadmin,svc_supplier,svc_auth ```  |
| include | string | Additional, comma separated supplier associations to include. Existing associations are `addresses`, `contacts`, and `bankAccounts`. | false | ``` include=addresses,bankAccounts ```  |

### Response code: 200

#### SupplierArray (application/json) 

```
[{
  "supplierId": "hard001",
  "supplierName": "jCatalog",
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
| addresses | array | List of addresses assigned to supplier. | true |  |
| bankAccounts | array | List of bank accounts assigned to supplier. | true |  |
| changedBy | string |  | true |  |
| changedOn | string |  | true |  |
| cityOfRegistration | string | City where the company is registered. | true |  |
| commercialRegisterNo | string |  | true |  |
| contacts | array | List of contacts assigned to supplier. | true |  |
| countryOfRegistration | string | Country where company is registered. It should country iso code, e.g. DE for Germany. | true |  |
| createdBy | string |  | true |  |
| createdOn | string |  | true |  |
| dunsNo | string | Duns stands for 'Data Universal Numbering System'. It is a nine-digit number issued by D&B (Dun & Bradstreet) and assigned to each business location in the D&B database having a unique, separate, and distinct operation to businesses for the purpose of identifying them. | false |  |
| foundedOn | string |  | true |  |
| globalLocationNo | string | Global Location Number as given out by GS1 member organizations. First three digits is country code e.g. 400 - Germany | true |  |
| homePage | string | Company homepage url. | true |  |
| legalForm | string |  | true |  |
| supplierId | string | Internal identifier of tradingPartner (humanReadable, i.e. alphanumeric). Ideally we generate a proposal based on name field by stripping spaces and invalid special chars, if required append a number for uniqueness, e.g. OpusCapita Software GmbH -> opuscapitasoftwaregmbh | true |  |
| supplierName | string | The official name of the company as registered, e.g. OpusCapita Software GmbH | true |  |
| taxIdentificationNo | string | A Tax Identification Number or TIN is an identifying number used for tax purposes in the United States. It may be assigned by the Social Security Administration or by the IRS (Internal Revenue Service.) | false |  |
| vatIdentificationNo | string | A value added tax identification number or VAT identification number (VATIN) is an identifier used in many countries, including the countries of the European Union, for value added tax purposes. VATIN uses a 2 digit prefix to denote country which in most cases is iso 639-1 alpha2 congruent. | false |  |

---
#### **POST**:
Adds a new supplier.

#### Supplier (application/json) 
Object representing a single supplier item.

```
{
  "supplierId": "hard001",
  "supplierName": "jCatalog",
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
}
 ```

##### *Supplier*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| supplierId | string | Internal identifier of tradingPartner (humanReadable, i.e. alphanumeric). Ideally we generate a proposal based on name field by stripping spaces and invalid special chars, if required append a number for uniqueness, e.g. OpusCapita Software GmbH -> opuscapitasoftwaregmbh | true |  |
| supplierName | string | The official name of the company as registered, e.g. OpusCapita Software GmbH | true |  |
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
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| contacts | array | List of contacts assigned to supplier. | true |  |
| addresses | array | List of addresses assigned to supplier. | true |  |
| bankAccounts | array | List of bank accounts assigned to supplier. | true |  |

### Response code: 200

#### Supplier (application/json) 
Object representing a single supplier item.

```
{
  "supplierId": "hard001",
  "supplierName": "jCatalog",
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
}
 ```

##### *Supplier*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| supplierId | string | Internal identifier of tradingPartner (humanReadable, i.e. alphanumeric). Ideally we generate a proposal based on name field by stripping spaces and invalid special chars, if required append a number for uniqueness, e.g. OpusCapita Software GmbH -> opuscapitasoftwaregmbh | true |  |
| supplierName | string | The official name of the company as registered, e.g. OpusCapita Software GmbH | true |  |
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
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| contacts | array | List of contacts assigned to supplier. | true |  |
| addresses | array | List of addresses assigned to supplier. | true |  |
| bankAccounts | array | List of bank accounts assigned to supplier. | true |  |

### Response code: 409
A supplier with the same supplierId but different set of properties already exists.

---

### /suppliers/{supplierId}

* **supplierId**: Identifier of a supplier.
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
  "supplierId": "hard001",
  "supplierName": "jCatalog",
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
}
 ```

##### *Supplier*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| supplierId | string | Internal identifier of tradingPartner (humanReadable, i.e. alphanumeric). Ideally we generate a proposal based on name field by stripping spaces and invalid special chars, if required append a number for uniqueness, e.g. OpusCapita Software GmbH -> opuscapitasoftwaregmbh | true |  |
| supplierName | string | The official name of the company as registered, e.g. OpusCapita Software GmbH | true |  |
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
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| contacts | array | List of contacts assigned to supplier. | true |  |
| addresses | array | List of addresses assigned to supplier. | true |  |
| bankAccounts | array | List of bank accounts assigned to supplier. | true |  |

---
#### **PUT**:
Updates a supplier.

#### Supplier (application/json) 
Object representing a single supplier item.

```
{
  "supplierId": "hard001",
  "supplierName": "jCatalog",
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
}
 ```

##### *Supplier*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| supplierId | string | Internal identifier of tradingPartner (humanReadable, i.e. alphanumeric). Ideally we generate a proposal based on name field by stripping spaces and invalid special chars, if required append a number for uniqueness, e.g. OpusCapita Software GmbH -> opuscapitasoftwaregmbh | true |  |
| supplierName | string | The official name of the company as registered, e.g. OpusCapita Software GmbH | true |  |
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
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| contacts | array | List of contacts assigned to supplier. | true |  |
| addresses | array | List of addresses assigned to supplier. | true |  |
| bankAccounts | array | List of bank accounts assigned to supplier. | true |  |

### Response code: 200

#### Supplier (application/json) 
Object representing a single supplier item.

```
{
  "supplierId": "hard001",
  "supplierName": "jCatalog",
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
}
 ```

##### *Supplier*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| supplierId | string | Internal identifier of tradingPartner (humanReadable, i.e. alphanumeric). Ideally we generate a proposal based on name field by stripping spaces and invalid special chars, if required append a number for uniqueness, e.g. OpusCapita Software GmbH -> opuscapitasoftwaregmbh | true |  |
| supplierName | string | The official name of the company as registered, e.g. OpusCapita Software GmbH | true |  |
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
| createdOn | string |  | true |  |
| changedOn | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |
| contacts | array | List of contacts assigned to supplier. | true |  |
| addresses | array | List of addresses assigned to supplier. | true |  |
| bankAccounts | array | List of bank accounts assigned to supplier. | true |  |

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
  "addressId":"central_office",
  "supplierId":"hard001",
  "salutation":"Supplier",
  "name1":"Central Office",
  "name2":null,
  "name3":null,
  "areaCode":null,
  "street":"BV Borussia 09 e.V.",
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
| email | string |  | true |  |
| zipCode | string |  | true |  |
| city | string |  | true |  |
| phoneNo | string |  | true |  |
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
  "addressId":"central_office",
  "supplierId":"hard001",
  "salutation":"Supplier",
  "name1":"Central Office",
  "name2":null,
  "name3":null,
  "areaCode":null,
  "street":"BV Borussia 09 e.V.",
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
| email | string |  | true |  |
| zipCode | string |  | true |  |
| city | string |  | true |  |
| phoneNo | string |  | true |  |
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
  "addressId":"central_office",
  "supplierId":"hard001",
  "salutation":"Supplier",
  "name1":"Central Office",
  "name2":null,
  "name3":null,
  "areaCode":null,
  "street":"BV Borussia 09 e.V.",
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
| email | string |  | true |  |
| zipCode | string |  | true |  |
| city | string |  | true |  |
| phoneNo | string |  | true |  |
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
  "addressId":"central_office",
  "supplierId":"hard001",
  "salutation":"Supplier",
  "name1":"Central Office",
  "name2":null,
  "name3":null,
  "areaCode":null,
  "street":"BV Borussia 09 e.V.",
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
| email | string |  | true |  |
| zipCode | string |  | true |  |
| city | string |  | true |  |
| phoneNo | string |  | true |  |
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
  "addressId":"central_office",
  "supplierId":"hard001",
  "salutation":"Supplier",
  "name1":"Central Office",
  "name2":null,
  "name3":null,
  "areaCode":null,
  "street":"BV Borussia 09 e.V.",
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
| email | string |  | true |  |
| zipCode | string |  | true |  |
| city | string |  | true |  |
| phoneNo | string |  | true |  |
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
  "addressId":"central_office",
  "supplierId":"hard001",
  "salutation":"Supplier",
  "name1":"Central Office",
  "name2":null,
  "name3":null,
  "areaCode":null,
  "street":"BV Borussia 09 e.V.",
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
| email | string |  | true |  |
| zipCode | string |  | true |  |
| city | string |  | true |  |
| phoneNo | string |  | true |  |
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
  "contactId": "Contact (Internal Buyer)",
  "contactType": "Sales",
  "title": "Mr",
  "firstName": "Max",
  "lastName": "Mustermann",
  "email": "dirk.fischbach@jcatalog.com",
  "mobile": "0136/456789",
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
| email | string |  | true |  |
| phone | string |  | true |  |
| mobile | string |  | true |  |
| department | string |  | true |  |
| fax | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |

---
#### **POST**:
Insert new Contact association fro Supplier

#### SupplierConstact (application/json) 
Object representing all contacts associated with a given supplier.

```
{
  "contactId": "Contact (Internal Buyer)",
  "contactType": "Sales",
  "title": "Mr",
  "firstName": "Max",
  "lastName": "Mustermann",
  "email": "dirk.fischbach@jcatalog.com",
  "mobile": "0136/456789",
  "supplierId": "hard001",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}
 ```

##### *SupplierConstact*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| title | string |  | true |  |
| contactType | string |  | true |  |
| firstName | string |  | true |  |
| lastName | string |  | true |  |
| email | string |  | true |  |
| phone | string |  | true |  |
| mobile | string |  | true |  |
| department | string |  | true |  |
| fax | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |

### Response code: 200

#### SupplierConstact (application/json) 
Object representing all contacts associated with a given supplier.

```
{
  "contactId": "Contact (Internal Buyer)",
  "contactType": "Sales",
  "title": "Mr",
  "firstName": "Max",
  "lastName": "Mustermann",
  "email": "dirk.fischbach@jcatalog.com",
  "mobile": "0136/456789",
  "supplierId": "hard001",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}
 ```

##### *SupplierConstact*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| title | string |  | true |  |
| contactType | string |  | true |  |
| firstName | string |  | true |  |
| lastName | string |  | true |  |
| email | string |  | true |  |
| phone | string |  | true |  |
| mobile | string |  | true |  |
| department | string |  | true |  |
| fax | string |  | true |  |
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

#### SupplierConstact (application/json) 
Object representing all contacts associated with a given supplier.

```
{
  "contactId": "Contact (Internal Buyer)",
  "contactType": "Sales",
  "title": "Mr",
  "firstName": "Max",
  "lastName": "Mustermann",
  "email": "dirk.fischbach@jcatalog.com",
  "mobile": "0136/456789",
  "supplierId": "hard001",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}
 ```

##### *SupplierConstact*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| title | string |  | true |  |
| contactType | string |  | true |  |
| firstName | string |  | true |  |
| lastName | string |  | true |  |
| email | string |  | true |  |
| phone | string |  | true |  |
| mobile | string |  | true |  |
| department | string |  | true |  |
| fax | string |  | true |  |
| changedBy | string |  | true |  |
| createdBy | string |  | true |  |

---
#### **PUT**:
Update SupplierContact association body

### Response code: 200

#### SupplierConstact (application/json) 
Object representing all contacts associated with a given supplier.

```
{
  "contactId": "Contact (Internal Buyer)",
  "contactType": "Sales",
  "title": "Mr",
  "firstName": "Max",
  "lastName": "Mustermann",
  "email": "dirk.fischbach@jcatalog.com",
  "mobile": "0136/456789",
  "supplierId": "hard001",
  "createdBy": "john.doe@ncc.com",
  "changedBy": "john.doe@ncc.com"
}
 ```

##### *SupplierConstact*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| id | string |  | true |  |
| supplierId | string |  | true |  |
| title | string |  | true |  |
| contactType | string |  | true |  |
| firstName | string |  | true |  |
| lastName | string |  | true |  |
| email | string |  | true |  |
| phone | string |  | true |  |
| mobile | string |  | true |  |
| department | string |  | true |  |
| fax | string |  | true |  |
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

#### application/json (application/json) 

##### *application/json*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|

---
#### **POST**:
Insert Bank Account to Supplier

#### application/json (application/json) 

##### *application/json*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|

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

#### application/json (application/json) 

##### *application/json*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|

---
#### **PUT**:
Update Supplier to Address association

#### application/json (application/json) 

##### *application/json*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|

### Response code: 200

#### application/json (application/json) 

##### *application/json*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|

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

