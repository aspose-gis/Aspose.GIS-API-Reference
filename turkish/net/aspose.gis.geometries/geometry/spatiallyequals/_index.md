---
title: "Geometry.SpatiallyEquals"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometrinin belirtilen bir geometriye mekânsal olarak eşit olup olmadığını belirler"
type: docs
weight: 370
url: /tr/net/aspose.gis.geometries/geometry/spatiallyequals/
---
## Geometry.SpatiallyEquals method

Bu geometrinin belirtilen geometriyle mekânsal olarak eşit olup olmadığını belirler.

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Bir geometri. |

### Dönüş Değeri

`true` eğer bu geometri belirtilen geometriye "spatially equals" ise. `false` aksi takdirde.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Geometrilerden biri, işlemin tamamlanamamasına neden olacak şekilde geçersiz. |
| ArgumentException | Geometrilerin [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) eşdeğer değildir. Geometrileri aynı mekansal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

## Açıklamalar

Bu yöntem DE-9IM kesişim matrisine göre eşitliği test eder. Bileşenlerin sırasına (ör. çokgenin iç halkalarının sırası), Z ve M değerlerine bağlı değildir. Temelde, iki geometrinin iki boyutlu uzaya yansıtıldığında aynı "space"i (uzayı) doldurup doldurmadığını test eder. Bu yöntem şuna eşdeğerdir:

```csharp
this.Relate(other, "T*F**FFF*");
```

DE-9IM hakkında daha fazla ayrıntı için OpenGIS Simple Features Specification'a bakın.

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


