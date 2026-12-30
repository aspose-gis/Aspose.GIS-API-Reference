---
title: "Geometry.Intersects"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometrinin belirtilen bir kapsamla kesişip kesişmediğini belirler."
type: docs
weight: 280
url: /tr/net/aspose.gis.geometries/geometry/intersects/
---
## Intersects(Extent) {#intersects}

Bu geometrinin belirtilen kapsamla kesişip kesişmediğini belirler.

```csharp
public bool Intersects(Extent extent)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kapsam | Kapsam | Kapsam. |

### Dönüş Değeri

`true` eğer bu geometri kapsamla kesişiyorsa; aksi takdirde `false`.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |

### Ayrıca Bakınız

* method [Intersects](../../../aspose.gis/extent/intersects/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Bu geometri ile belirtilen geometrinin kesişip kesişmediğini belirler.

```csharp
public bool Intersects(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Bir geometri. |

### Dönüş Değeri

`true` eğer bu geometri başka bir geometriyle "mekansal olarak kesişiyorsa". Aksi takdirde `false`.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Geometrilerden biri, işlemin tamamlanamamasına neden olacak şekilde geçersiz. |
| ArgumentException | Geometrilerin [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) eşdeğer değildir. Geometrileri aynı mekansal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

## Açıklamalar

Bu yöntem şuna eşittir:

```csharp
!this.Disjoint(other);
```

Bu, [`Disjoint`](../../igeometry/disjoint/) işleminin olumsuzudur. Daha fazla ayrıntı için [`Disjoint`](../../igeometry/disjoint/) sayfasına bakın.

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


