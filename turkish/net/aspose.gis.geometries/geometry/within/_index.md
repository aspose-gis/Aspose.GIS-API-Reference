---
title: "Geometry.Within"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometrinin belirtilen bir kapsam içinde olup olmadığını belirler"
type: docs
weight: 450
url: /tr/net/aspose.gis.geometries/geometry/within/
---
## Within(Extent) {#within}

Bu geometrinin belirtilen kapsam içinde olup olmadığını belirler.

```csharp
public bool Within(Extent extent)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kapsam | Kapsam | Kapsam. |

### Dönüş Değeri

`true` eğer bu geometri kapsam içindeyse; `false` aksi takdirde.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |

### Ayrıca Bakınız

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

Bu geometrinin belirtilen geometri içinde olup olmadığını belirler.

```csharp
public bool Within(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Bir geometri. |

### Dönüş Değeri

`true` eğer bu geometri başka bir geometriye "spatially within" ise. `false` aksi takdirde.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Geometrilerden biri, işlemin tamamlanamamasına neden olacak şekilde geçersiz. |
| ArgumentException | Geometrilerin [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) eşdeğer değildir. Geometrileri aynı mekansal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

## Açıklamalar

Bu yöntem, bir geometrinin DE-9IM kesişim matrisi açısından başka bir geometri içinde olup olmadığını test eder. Bir geometri, diğer bir geometri her noktasını içeriyorsa ve geometri içleri kesişiyorsa, bir geometri diğerinin içinde kabul edilir. Bu yöntem şuna eşittir:

```csharp
this.Relate(other, "T*F**F***");
```

DE-9IM ve "spatially within" ilişkisi hakkında daha fazla detay için OpenGIS Simple Features Specification'a bakın.

### Ayrıca Bakınız

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


