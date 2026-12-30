---
title: "TopoJsonDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API Referansı"
description: "TopoJsonDriver yöntemi. Belirtilen uzamsal referans sisteminin sürücü tarafından desteklenip desteklenmediğini belirler"
type: docs
weight: 60
url: /tr/net/aspose.gis.formats.topojson/topojsondriver/supportsspatialreferencesystem/
---
## TopoJsonDriver.SupportsSpatialReferenceSystem method

Belirtilen uzamsal referans sisteminin sürücü tarafından desteklenip desteklenmediğini belirler.

```csharp
public override bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Boolean değer, belirtilen uzamsal referans sisteminin sürücü tarafından desteklenip desteklenmediğini gösterir.

## Açıklamalar

TopoJSON için, desteklenen tek uzamsal referans sistemi 'null'dır, çünkü TopoJSON dosyasında uzamsal referans sistemi bilgisi depolanamaz ve TopoJSON spesifikasyonu, TopoJSON dosyasındaki geometrilerin uzamsal referans sisteminin ne olduğunu belirtmez.

### Ayrıca Bakınız

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)


