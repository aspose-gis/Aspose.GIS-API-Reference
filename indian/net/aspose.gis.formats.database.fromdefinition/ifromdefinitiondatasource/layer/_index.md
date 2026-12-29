---
title: "IFromDefinitionDataSource.Layer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IFromDefinitionDataSource प्रॉपर्टी। ऐसी प्रॉपर्टी जो एक ऑब्जेक्ट लौटाती है जो IQueryable को इम्प्लीमेंट करती है और डेटाबेस के विरुद्ध LINQ क्वेरी करने की अनुमति देती है।"
type: docs
weight: 10
url: /hi/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/
---
## IFromDefinitionDataSource.Layer property

एक प्रॉपर्टी जो एक ऑब्जेक्ट लौटाती है जो IQueryable को इम्प्लीमेंट करता है और डेटाबेस के खिलाफ LINQ क्वेरीज़ करने की अनुमति देता है।

```csharp
public IQueryable<Feature> Layer { get; }
```

### रिटर्न वैल्यू

IQueryable

## टिप्पणियाँ

इसके अलावा क्वेरी को मानक तरीके से ToArray() या ToList() के माध्यम से सिंक्रोनस रूप से निष्पादित किया जा सकता है, या पूरी लेयर के निष्कर्षण के साथ असिंक्रोनस तरीके से [`ToVectorLayerAsync`](../../queryablelayerextension/tovectorlayerasync/) का उपयोग किया जा सकता है।

### साथ ही देखें

* class [Feature](../../../aspose.gis/feature/)
* interface [IFromDefinitionDataSource](../)
* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../ifromdefinitiondatasource/)
* assembly [Aspose.GIS](../../../)


