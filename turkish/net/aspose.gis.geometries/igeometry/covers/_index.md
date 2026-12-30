---
title: "IGeometry.Covers"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IGeometry yöntemi. Bu geometrinin belirtilen bir geometriyi kapsayıp kapsamadığını belirler"
type: docs
weight: 150
url: /tr/net/aspose.gis.geometries/igeometry/covers/
---
## IGeometry.Covers method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) geometrilerinin eşdeğer olmadığı görülmektedir. Geometrileri aynı uzamsal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

## Açıklamalar

Bu yöntem, bir geometrinin DE-9IM kesişim matrisi açısından başka bir geometriyi kapsayıp kapsamadığını test eder. Bir geometri, diğer geometrinin tüm noktalarını içeriyorsa onu kapsar. Bu yöntem, [`SpatiallyContains`](../spatiallycontains/) yöntemine benzer, ancak iç ve sınır noktalarını ayırt etmediği için `true` değerini daha sık döndürür. Dolayısıyla, geometri A, geometri B'nin sınırında yer alıyorsa, [`SpatiallyContains`](../spatiallycontains/) `false` döndürürken bu yöntem `true` döndürür. Bu yöntem şuna eşittir:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Ayrıca Bakınız

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


