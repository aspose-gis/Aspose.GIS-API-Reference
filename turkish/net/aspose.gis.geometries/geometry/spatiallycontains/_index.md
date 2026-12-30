---
title: "Geometry.SpatiallyContains"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometrinin belirli bir geometriyi mekânsal olarak içerip içermediğini belirler."
type: docs
weight: 360
url: /tr/net/aspose.gis.geometries/geometry/spatiallycontains/
---
## Geometry.SpatiallyContains method

Bu geometrinin belirtilen geometriyi mekânsal olarak içerip içermediğini belirler.

```csharp
public bool SpatiallyContains(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Bir geometri. |

### Dönüş Değeri

`true` eğer bu geometri başka bir geometriyi "spatially contains" ise. `false` aksi takdirde.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Geometrilerden biri, işlemin tamamlanamamasına neden olacak şekilde geçersiz. |
| ArgumentException | Geometrilerin [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) eşdeğer değildir. Geometrileri aynı mekansal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

## Açıklamalar

Bu yöntem, bir geometrinin DE-9IM kesişim matrisi açısından başka bir geometriyi içerip içermediğini test eder. Bu yöntem şuna eşdeğerdir:

```csharp
other.Within(this);
```

### Ayrıca Bakınız

* method [Within](../../igeometry/within/)
* method [Covers](../../igeometry/covers/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


