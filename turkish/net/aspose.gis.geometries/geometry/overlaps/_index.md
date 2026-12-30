---
title: "Geometry.Overlaps"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometrinin belirtilen bir geometriyle çakışıp çakışmadığını belirler."
type: docs
weight: 290
url: /tr/net/aspose.gis.geometries/geometry/overlaps/
---
## Geometry.Overlaps method

Bu geometrinin belirtilen geometriyle örtüşüp örtüşmediğini belirler.

```csharp
public bool Overlaps(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Bir geometri. |

### Dönüş Değeri

`true` bu geometri başka bir geometriyle "spatially overlaps" ise. `false` aksi takdirde.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Geometrilerden biri, işlemin tamamlanamamasına neden olacak şekilde geçersiz. |
| ArgumentException | Geometrilerin [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) eşdeğer değildir. Geometrileri aynı mekansal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

## Açıklamalar

Bu yöntem, geometrilerin DE-9IM kesişim matrisi açısından çakışıp çakışmadığını test eder. İki geometri, bazı ancak tüm iç noktaları ortak değilse ve geometrilerin kesişimi, geometrilerin kendileriyle aynı boyutta ise çakışır. İki Point geometrisi veya iki Surface geometrisi için bu yöntem şuna eşdeğerdir:

```csharp
this.Relate(other, "T*T***T**");
```

İki Line geometrisi için bu yöntem şuna eşdeğerdir:

```csharp
this.Relate(other, "1*T***T**");
```

Eşit olmayan [`Dimension`](../../igeometry/dimension/) değerine sahip iki geometri için bu yöntem her zaman `false` döndürür. DE-9IM ve "spatially overlaps" ilişkisi hakkında daha fazla detay için OpenGIS Simple Features Specification'a bakın.

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


