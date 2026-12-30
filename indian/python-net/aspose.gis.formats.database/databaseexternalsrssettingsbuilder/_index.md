---
title: "DatabaseExternalSrsSettingsBuilder क्लास"
type: docs
weight: 30
url: /hi/python-net/aspose.gis.formats.database/databaseexternalsrssettingsbuilder/
---

**Summary:** Provides the possibility of configuring a database query to retrieve a list of used spatial reference systems.

**Module:** [aspose.gis.formats.database](/psd/python-net/aspose.gis.formats.database/)

**Full Name:** aspose.gis.formats.database.DatabaseExternalSrsSettingsBuilder

**Aspose.PSD Version:** 25.9.0

## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [end_external_srs()](#end_external_srs__1) | बाहरी srs की कॉन्फ़िगरेशन पूर्ण करें और पैरेंट कॉन्टेक्स्ट लौटाएँ। |
| [external_srs_fields(auth_srid_field, sr_text_field)](#external_srs_fields_auth_srid_field_sr_text_field_2) | विशेष फ़ील्ड नाम निर्दिष्ट करता है जिससे अतिरिक्त रूप से अनुरोधित spatial reference systems के बारे में जानकारी पढ़ी जा सके। |


### Method: end_external_srs() {#end_external_srs__1}


```
 end_external_srs() 
```

बाहरी srs की कॉन्फ़िगरेशन पूर्ण करें और पैरेंट कॉन्टेक्स्ट लौटाएँ।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [DatabaseQueryDataSourceBuilder](/psd/python-net/aspose.gis.formats.database/databasequerydatasourcebuilder) | [DatabaseQueryDataSourceBuilder](/psd/python-net/aspose.gis.formats.database/databasequerydatasourcebuilder/) |


### Method: external_srs_fields(auth_srid_field, sr_text_field) {#external_srs_fields_auth_srid_field_sr_text_field_2}


```
 external_srs_fields(auth_srid_field, sr_text_field) 
```

विशेष फ़ील्ड नाम निर्दिष्ट करता है जिससे अतिरिक्त रूप से अनुरोधित spatial reference systems के बारे में जानकारी पढ़ी जा सके।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| auth_srid_field | स्ट्रिंग | spatial reference id पढ़ने के लिए फ़ील्ड, डिफ़ॉल्ट: auth_srid। |
| sr_text_field | स्ट्रिंग | WKT द्वारा प्रदर्शित स्थानिक निर्देशांक प्रणाली को पढ़ने के लिए फ़ील्ड, डिफ़ॉल्ट: srtext. |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [DatabaseExternalSrsSettingsBuilder](/psd/python-net/aspose.gis.formats.database/databaseexternalsrssettingsbuilder) | [DatabaseExternalSrsSettingsBuilder](/psd/python-net/aspose.gis.formats.database/databaseexternalsrssettingsbuilder/) |


