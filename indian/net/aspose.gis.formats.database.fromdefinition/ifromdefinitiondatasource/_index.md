---
title: "इंटरफ़ेस IFromDefinitionDataSource"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Formats.Database.FromDefinition.IFromDefinitionDataSource इंटरफ़ेस। LINQ के माध्यम से डेटाबेस से जियोस्पेशियल डेटा पढ़ने और उन्हें अपडेट करने की क्षमता प्रदान करता है।"
type: docs
weight: 1770
url: /hi/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/
---
## IFromDefinitionDataSource interface

डेटाबेस से LINQ के माध्यम से जियोस्पेशियल डेटा पढ़ने और उन्हें अपडेट करने की क्षमता प्रदान करता है।

```csharp
public interface IFromDefinitionDataSource
```

## गुण

| नाम | विवरण |
| --- | --- |
| [Layer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/) { get; } | एक प्रॉपर्टी जो एक ऑब्जेक्ट लौटाती है जो IQueryable को इम्प्लीमेंट करता है और डेटाबेस के खिलाफ LINQ क्वेरीज़ करने की अनुमति देता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [GetEmptyLayer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/getemptylayer/)() | एक खाली लेयर बनाने की अनुमति देता है। यह तब उपयोगी हो सकता है जब केवल डेटाबेस में नया रिकॉर्ड जोड़ा जा रहा हो। लेकिन बाद में लेयर को नए जोड़े गए रिकॉर्ड्स को संपादित करने के लिए उपयोग किया जा सकता है। |
| [SubmitChangesAsync](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/submitchangesasync/)() | अंतिम निकाले गए लेयर में संचित परिवर्तन को सहेजने की अनुमति देता है। |
| [UseConnection](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/useconnection/)(DbConnection) | अनिवार्य कॉन्फ़िगरेशन, वर्तमान कनेक्शन। |
| [UseTransaction](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/usetransaction/)(DbTransaction) | यह अनिवार्य सेटिंग नहीं है, यदि लेन‑देन के भीतर कई ऑपरेशन्स करना आवश्यक हो तो। |

### साथ ही देखें

* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../aspose.gis.formats.database.fromdefinition/)
* assembly [Aspose.GIS](../../)


