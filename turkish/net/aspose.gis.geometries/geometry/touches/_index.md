---
title: "Geometry.Touches"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometri ile belirtilen bir geometrinin temas edip etmediğini belirler"
type: docs
weight: 430
url: /tr/net/aspose.gis.geometries/geometry/touches/
---
## Geometry.Touches method

Bu geometri ile belirtilen geometrinin temas edip etmediğini belirler.

```csharp
public bool Touches(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Bir geometri. |

### Dönüş Değeri

`true` eğer bu geometri başka bir geometriyi "spatially touches" ise. `false` aksi takdirde.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Geometrilerden biri, işlemin tamamlanamamasına neden olacak şekilde geçersiz. |
| ArgumentException | Geometrilerin [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) eşdeğer değildir. Geometrileri aynı mekansal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

## Açıklamalar

Bu yöntem, geometrilerin DE-9IM kesişim matrisi açısından birbirine dokunup dokunmadığını test eder. İki geometri, ortak en az bir sınır noktası paylaşır ancak iç nokta paylaşmazsa birbirine dokunur. Yani: iki [`LineString`](../../linestring/) bir uç nokta paylaşırsa ancak bir segment paylaşmazsa birbirine dokunur, iki çokgen dış veya iç halka kısmını paylaşırsa ancak içleri çakışmazsa birbirine dokunur. Bu yöntem şuna eşittir:

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

DE-9IM ve "spatially touches" ilişkisi hakkında daha fazla ayrıntı için OpenGIS Simple Features Specification'a bakın.

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


