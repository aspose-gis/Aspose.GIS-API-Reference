---
title: "DatabaseQueryDataSourceBuilder.AsTrackableForChanges"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "DatabaseQueryDataSourceBuilder मेथड। परिणामी लेयर को बदलावों को ट्रैक करने के लिए कॉन्फ़िगर करें और किए गए बदलावों को सिंक्रनाइज़ करने के लिए डेटा सोर्स बनाएं"
type: docs
weight: 20
url: /hi/net/aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/
---
## DatabaseQueryDataSourceBuilder.AsTrackableForChanges method

परिणामी लेयर को बदलावों को ट्रैक करने के लिए कॉन्फ़िगर करें और किए गए बदलावों को सिंक्रनाइज़ करने के लिए एक डेटा स्रोत बनाएं।

```csharp
public DatabaseEditableDataSourceBuilder AsTrackableForChanges(string tableName, 
    string identityAttribute, bool overwriteSameKey = false, string dbFunc = "ST_GeomFromWKB")
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| tableName | String | वह टेबल का नाम जहाँ बदलाव किए जाएंगे। |
| identityAttribute | String | एक फीचर का वह एट्रिब्यूट जो उसे विशिष्ट रूप से पहचानने के लिए उपयोग किया जाएगा। |
| overwriteSameKey | बूलियन | यदि यह फ़्लैग true पर सेट किया जाता है, तो लेयर में पहले से मौजूद समान यूनिक आइडेंटिफ़ायर वाले नए जोड़े गए फीचर्स को वर्तमान वाले से ओवरराइट किया जाएगा, और यदि अंतर पाए जाते हैं तो डेटा को अपडेटेड के रूप में पढ़ा जाएगा। |
| dbFunc | String | फ़ंक्शन जो SQL क्वेरी में प्रदान किया जाएगा ताकि बाइनरी डेटा को वर्तमान डेटाबेस के जियोग्राफिक डेटा प्रतिनिधित्व में परिवर्तित किया जा सके। |

### रिटर्न वैल्यू

[`DatabaseEditableDataSourceBuilder`](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)

### साथ ही देखें

* class [DatabaseEditableDataSourceBuilder](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


