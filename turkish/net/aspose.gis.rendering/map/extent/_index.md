---
title: "Map.Extent"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Map özelliği. Haritanın render edileceği sınırları belirtir. Null olarak ayarlanırsa, tüm katmanlardaki tüm geometrileri içerecek şekilde render sırasında kapsam hesaplanır."
type: docs
weight: 40
url: /tr/net/aspose.gis.rendering/map/extent/
---
## Map.Extent property

Renderlenecek haritanın sınırlarını belirtir. `null` olarak ayarlanırsa, kapsam, tüm katmanlardaki tüm geometrileri içerecek şekilde renderleme sırasında hesaplanır.

```csharp
public Extent Extent { get; set; }
```

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | [`IsValid`](../../../aspose.gis/extent/isvalid/) `false`'dur.[`Width`](../../../aspose.gis/extent/width/) sıfırdan küçük veya eşittir.[`Height`](../../../aspose.gis/extent/height/) sıfırdan küçük veya eşittir.[`SpatialReferenceSystem`](../../../aspose.gis/extent/spatialreferencesystem/) `null`'dur. |

## Açıklamalar

Kapsamın uzamsal referans sistemi haritanın uzamsal referans sistemine eşit değilse, kapsam render sırasında hedef uzamsal referans sistemine dönüştürülür.

### Ayrıca Bakınız

* class [Extent](../../../aspose.gis/extent/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


