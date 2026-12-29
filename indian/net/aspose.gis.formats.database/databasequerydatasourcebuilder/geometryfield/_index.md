---
title: "DatabaseQueryDataSourceBuilder.GeometryField"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "DatabaseQueryDataSourceBuilder मेथड। उस फ़ील्ड का नाम कॉन्फ़िगर करता है जिससे जियोमेट्री निकाली जाएगी"
type: docs
weight: 40
url: /hi/net/aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/
---
## DatabaseQueryDataSourceBuilder.GeometryField method

ज्यामिति निकाले जाने वाले फ़ील्ड का नाम कॉन्फ़िगर करता है।

```csharp
public DatabaseQueryDataSourceBuilder GeometryField(string name)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| नाम | String | ज्यामिति फ़ील्ड का नाम। |

### रिटर्न वैल्यू

[`DatabaseQueryDataSourceBuilder`](../)

## टिप्पणियाँ

वर्तमान में समर्थित बाइनरी फ़ॉर्मेट अर्थात डेटाबेस पक्ष पर मेथड्स हैं ST_AsBinary, ST_AsWKB, ST_AsEWKB। और यदि आप Extended WKB के अलावा अन्य मेथड्स का उपयोग करते हैं, जो पहले से srs id (srid) शामिल करता है, तो आपको srid जानकारी के साथ एक अतिरिक्त फ़ील्ड का उपयोग करना चाहिए और इसे [`SridField`](../sridfield/) के माध्यम से कॉन्फ़िगर करना चाहिए।

### साथ ही देखें

* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


