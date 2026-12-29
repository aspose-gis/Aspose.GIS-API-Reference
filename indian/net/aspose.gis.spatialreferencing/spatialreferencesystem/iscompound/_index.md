---
title: "SpatialReferenceSystem.IsCompound"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "SpatialReferenceSystem प्रॉपर्टी। यह लौटाता है कि यह SRS दो SRS के संघ के रूप में सम्मिलित है या नहीं। सम्मिलित SRS में निम्नलिखित SRS संयोजन मान्य माने जाते हैं: Geographic SRS + Vertical SRS, इस स्थिति में सम्मिलित SRS का प्रकार Geographic होगा। Projected SRS + Vertical SRS, इस स्थिति में सम्मिलित SRS का प्रकार Projected होगा। यदि SRS के संयोजन अलग हैं तो सम्मिलित SRS का प्रकार Unknown होगा।"
type: docs
weight: 130
url: /hi/net/aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/
---
## SpatialReferenceSystem.IsCompound property

यह बताता है कि यह SRS संयुक्त (दो SRS का संघ) है या नहीं। संयुक्त SRS में निम्नलिखित संयोजन मान्य माने जाते हैं: Geographic SRS + Vertical SRS, इस स्थिति में संयुक्त SRS का प्रकार Geographic होगा। Projected SRS + Vertical SRS, इस स्थिति में संयुक्त SRS का प्रकार Projected होगा। यदि SRS के संयोजन भिन्न होते हैं, तो संयुक्त SRS का प्रकार Unknown होगा।

```csharp
public virtual bool IsCompound { get; }
```

## टिप्पणियाँ

WKT में यह COMPD_CS है।

### साथ ही देखें

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


