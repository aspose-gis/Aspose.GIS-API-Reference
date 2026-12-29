---
title: "VectorLayer.NearestTo"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "VectorLayer मेथड। प्रदान किए गए निर्देशांक के निकटतम फीचर प्राप्त करता है।"
type: docs
weight: 170
url: /hi/net/aspose.gis/vectorlayer/nearestto/
---
## NearestTo(double, double) {#nearestto_1}

प्रदान किए गए निर्देशांक के निकटतम फीचर प्राप्त करता है।

```csharp
public Feature NearestTo(double x, double y)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| x | Double | निर्देशांक का X। |
| y | Double | निर्देशांक का Y। |

### रिटर्न वैल्यू

प्रदान किए गए निर्देशांक का निकटतम फीचर।

### साथ ही देखें

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## NearestTo(IPoint) {#nearestto}

प्रदान किए गए बिंदु के निकटतम फीचर प्राप्त करता है।

```csharp
public Feature NearestTo(IPoint point)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| बिंदु | IPoint | बिंदु। |

### रिटर्न वैल्यू

प्रदान किए गए बिंदु का निकटतम फीचर।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | बिंदु `null` है। |
| ArgumentException | बिंदु खाली है या मान्य नहीं है। |

### साथ ही देखें

* class [Feature](../../feature/)
* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


