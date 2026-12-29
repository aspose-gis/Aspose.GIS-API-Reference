---
title: "XyzTiles.GetTiles"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "XyzTiles मेथड। स्पैशियल बाउंडिंग बॉक्स और ज़ूम लेवल द्वारा टाइल्स लोड करता है"
type: docs
weight: 40
url: /hi/net/aspose.gis.formats.xyztile/xyztiles/gettiles/
---
## XyzTiles.GetTiles method

स्थानिक बाउंडिंग बॉक्स और ज़ूम स्तर के आधार पर टाइल्स लोड करता है।

```csharp
public IEnumerable<WebTile> GetTiles(int zoom, Extent extent)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| ज़ूम | Int32 | टाइल लोड करने के लिए ज़ूम लेवल। सबसे उच्च ज़ूम लेवल 0 है। अधिकांश टाइल प्रदाताओं के पास लगभग 22 अधिकतम ज़ूम लेवल होते हैं। |
| एक्स्टेंट | एक्स्टेंट | टाइल्स लोड करने के लिए बाउंडिंग बॉक्स। यदि नहीं दिया गया तो Wgs84 स्पैशियल रेफ़रेंस उपयोग किया जाएगा। |

### रिटर्न वैल्यू

वेब टाइल्स।

### साथ ही देखें

* class [WebTile](../../../aspose.gis.raster.web/webtile/)
* class [Extent](../../../aspose.gis/extent/)
* class [XyzTiles](../)
* namespace [Aspose.Gis.Formats.XyzTile](../../xyztiles/)
* assembly [Aspose.GIS](../../../)


