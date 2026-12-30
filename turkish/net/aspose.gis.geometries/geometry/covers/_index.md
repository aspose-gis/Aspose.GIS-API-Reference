---
title: "Geometry.Covers"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometrinin belirtilen bir geometriyi kapsayıp kapsamadığını belirler"
type: docs
weight: 160
url: /tr/net/aspose.gis.geometries/geometry/covers/
---
## Geometry.Covers method

Bu geometrinin belirtilen bir geometriyi kapsayıp kapsamadığını belirler.

```csharp
public bool Covers(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Bir geometri. |

### Dönüş Değeri

`true` eğer bu geometri başka bir geometriyi "spatially covers" ise. `false` aksi takdirde.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Geometrilerden biri, işlemin tamamlanamamasına neden olacak şekilde geçersiz. |
| ArgumentException | Geometrilerin [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) eşdeğer değildir. Geometrileri aynı mekansal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

## Açıklamalar

Bu yöntem bir geometrinin DE-9IM kesişim matrisine göre başka bir geometriyi kapsayıp kapsamadığını test eder. Bir geometri, diğer geometrinin her noktasını içeriyorsa onu kapsar. Bu yöntem [`SpatiallyContains`](../../igeometry/spatiallycontains/) yöntemine benzer, ancak iç ve sınır noktalarını ayırt etmediği için `true` değerini daha sık döndürür. Dolayısıyla, geometri A, geometri B'nin sınırında yer alıyorsa, [`SpatiallyContains`](../../igeometry/spatiallycontains/) `false` döndürürken bu yöntem `true` döndürür. Bu yöntem şuna eşdeğerdir:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Ayrıca Bakınız

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


