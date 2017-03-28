# Entities

* [TradingPartner](#tradingpartner)

## TradingPartner

##### Attributes

| Name | Type | Attributes | Key Target | Description |
|------|:----:|:----------:|:----------:|------------:|
| id | STRING(30) | PK, NN |  | internal identifier |
| name | STRING(250) |  |  | Internal human readable name, the official name of the company as registered |
| homePage | STRING(250) |  |  | company homepage |
| statusId | STRING(50) |  |  | indicating what is the status or lifecycle, e.g. onboarding |
| dunsNo | STRING(20) |  |  | Duns stands for Data Universal Numbering System |
| vatIdentificationNo | STRING(16) |  |  | A value added tax identification number or VAT identification number (VATIN) |
| taxIdentificationNo | STRING(20) |  |  | A Tax Identification Number or TIN is an identifying number used for tax purposes |
| commercialRegisterNo | STRING(20) |  |  | Example: &quot;Amtsgericht Dortmund HRB 28782&quot; for a german registration |
| cityOfRegistration | STRING(250) |  |  | City where the company is registered |
| countryOfRegistration | STRING(250) |  |  | Country where company is registered |
| globalLocationNo | STRING(13) |  |  | Global Location Number as given out by GS1 member organizations.
First three digits is country code e.g. 400 - Germany |

