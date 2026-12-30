---
title: "Identifier क्लास"
type: docs
weight: 110
url: /hi/python-net/aspose.gis.spatialreferencing/identifier/
---

**Summary:** Represents an identifier - a reference to external description of an object.<br/>            If you create a SRS from WKT, [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier/) corresponds to "AUTHORITY" keyword.

**Module:** [aspose.gis.spatialreferencing](/psd/python-net/aspose.gis.spatialreferencing/)

**Full Name:** aspose.gis.spatialreferencing.Identifier

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **विवरण** |
| :- | :- |
| [Identifier(authority_name, authority_unique_identifier)](#Identifier_authority_name_authority_unique_identifier_1) | नया उदाहरण बनाएं। |
## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| authority_name | string | r | एक प्राधिकरण का नाम, जिसने एक [Identifier.authority_unique_identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier/) प्रदान किया। |
| authority_unique_identifier | string | r | एक अनोखा तरीका जिससे किसी वस्तु को एक [Identifier.authority_name](/psd/python-net/aspose.gis.spatialreferencing/identifier/) के भीतर दर्शाया जा सकता है। |
## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [epsg(epsg_code)](#epsg_epsg_code_1) | एक नया Identifier बनाता है जो कोड <paramref name="epsgCode" /> के साथ EPSG पहचानकर्ता को दर्शाता है। |
| [get_epsg_code()](#get_epsg_code__2) | यदि यह वस्तु एक वैध EPSG पहचानकर्ता का प्रतिनिधित्व करती है (उदा. - प्राधिकरण नाम "EPSG" है और प्राधिकरण का अद्वितीय पहचानकर्ता पूर्णांक है) -<br/>            इसे लौटाएँ। अन्यथा - -1 लौटाएँ। |


### Constructor: Identifier(authority_name, authority_unique_identifier) {#Identifier_authority_name_authority_unique_identifier_1}


```
 Identifier(authority_name, authority_unique_identifier) 
```

नया उदाहरण बनाएं।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| authority_name | string | [Identifier.authority_name](/psd/python-net/aspose.gis.spatialreferencing/identifier/). |
| authority_unique_identifier | string | [Identifier.authority_unique_identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier/). |

### Method: epsg(epsg_code)  [static] {#epsg_epsg_code_1}


```
 epsg(epsg_code) 
```

एक नया Identifier बनाता है जो कोड <paramref name="epsgCode" /> के साथ EPSG पहचानकर्ता को दर्शाता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| epsg_code | int | EPSG कोड। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | नया पहचानकर्ता जिसमें [Identifier.authority_name](/psd/python-net/aspose.gis.spatialreferencing/identifier/) "EPSG" और [Identifier.authority_unique_identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier/) <paramref name="epsgCode" /> है।<br/>            यदि <paramref name="epsgCode" /> 0 से कम है - <see langword="null" /> लौटाएँ; |


### Method: get_epsg_code() {#get_epsg_code__2}


```
 get_epsg_code() 
```

यदि यह वस्तु एक वैध EPSG पहचानकर्ता का प्रतिनिधित्व करती है (उदा. - प्राधिकरण नाम "EPSG" है और प्राधिकरण का अद्वितीय पहचानकर्ता पूर्णांक है) -<br/>            इसे लौटाएँ। अन्यथा - -1 लौटाएँ।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| int | इस वस्तु द्वारा दर्शाया गया EPSG पहचानकर्ता। यदि यह वस्तु EPSG पहचानकर्ता का प्रतिनिधित्व नहीं करती है - -1 लौटाएँ। |


