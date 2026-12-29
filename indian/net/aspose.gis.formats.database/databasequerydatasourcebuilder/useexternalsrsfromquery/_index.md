---
title: "DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "DatabaseQueryDataSourceBuilder मेथड। आपको डेटा स्रोत को कॉन्फ़िगर करने की अनुमति देता है ताकि वह Aspose.GIS लाइब्रेरी में पूर्वस्थापित डेटा को बायपास करके थर्ड‑पार्टी स्पैशियल रेफ़रेंस सिस्टम डेटा का उपयोग करे।"
type: docs
weight: 60
url: /hi/net/aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/
---
## DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery method

आपको डेटा स्रोत को कॉन्फ़िगर करने की अनुमति देता है ताकि वह थर्ड-पार्टी स्पैशियल रेफ़रेंस सिस्टम डेटा का उपयोग करे, Aspose.GIS लाइब्रेरी में पहले से स्थापित डेटा को बायपास करते हुए।

```csharp
public DatabaseExternalSrsSettingsBuilder UseExternalSrsFromQuery(string srsQuery)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| srsQuery | String | मुख्य क्वेरी में फीचर्स प्राप्त करने के लिए उपयोग किए गए अतिरिक्त स्पैशियल कोऑर्डिनेट सिस्टम की जानकारी प्राप्त करने के लिए क्वेरी। |

### रिटर्न वैल्यू

[`DatabaseExternalSrsSettingsBuilder`](../../databaseexternalsrssettingsbuilder/)

## टिप्पणियाँ

यह जानना महत्वपूर्ण है कि यदि डेटाबेस से पहले निकाले गए स्पैशियल रेफ़रेंस सिस्टम की सूची में अनुपस्थिति है लेकिन मुख्य क्वेरी में उपयोग किया गया है, तो लाइब्रेरी बिल्ट‑इन srs का उपयोग करने की कोशिश करेगी। क्वेरी उदाहरण: SELECT auth_srid, srtext FROM spatial_ref_sys WHERE srid = 4284

### साथ ही देखें

* class [DatabaseExternalSrsSettingsBuilder](../../databaseexternalsrssettingsbuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


