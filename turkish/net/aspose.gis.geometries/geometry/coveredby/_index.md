---
title: "Geometry.CoveredBy"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometrinin belirtilen bir geometri tarafından kapsanıp kapsanmadığını belirler"
type: docs
weight: 150
url: /tr/net/aspose.gis.geometries/geometry/coveredby/
---
## Geometry.CoveredBy method

Bu geometrinin belirtilen bir geometri tarafından kapsanıp kapsanmadığını belirler.

```csharp
public bool CoveredBy(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Bir geometri. |

### Dönüş Değeri

`true` eğer bu geometri başka bir geometri tarafından "mekansal olarak kapsanıyorsa". Aksi takdirde `false`.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Geometrilerden biri, işlemin tamamlanamamasına neden olacak şekilde geçersiz. |
| ArgumentException | Geometrilerin [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) eşdeğer değildir. Geometrileri aynı mekansal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

## Açıklamalar

Bu yöntem, bir geometrinin DE-9IM kesişim matrisi açısından başka bir geometri tarafından kapsanıp kapsanmadığını test eder. Bu yöntem şuna eşittir:

```csharp
other.Covers(this);
```

### Ayrıca Bakınız

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [Covers](../../igeometry/covers/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


