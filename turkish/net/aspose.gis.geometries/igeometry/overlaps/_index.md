---
title: "IGeometry.Overlaps"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IGeometry yöntemi. Bu geometrinin belirtilen bir geometriyle örtüşüp örtüşmediğini belirler."
type: docs
weight: 280
url: /tr/net/aspose.gis.geometries/igeometry/overlaps/
---
## IGeometry.Overlaps method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) geometrilerinin eşdeğer olmadığı görülmektedir. Geometrileri aynı uzamsal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

## Açıklamalar

Bu yöntem, geometrilerin DE-9IM kesişim matrisi açısından çakışıp çakışmadığını test eder. İki geometri, bazı ancak tüm iç noktaları ortak değilse ve geometrilerin kesişimi, geometrilerin kendileriyle aynı boyutta ise çakışır. İki Point geometrisi veya iki Surface geometrisi için bu yöntem şuna eşdeğerdir:

```csharp
this.Relate(other, "T*T***T**");
```

İki Line geometrisi için bu yöntem şuna eşdeğerdir:

```csharp
this.Relate(other, "1*T***T**");
```

Eşit olmayan [`Dimension`](../dimension/) değerine sahip iki geometri için bu yöntem her zaman `false` döndürür. DE-9IM ve "spatially overlaps" ilişkisi hakkında daha fazla ayrıntı için OpenGIS Simple Features Specification'a bakın.

### Ayrıca Bakınız

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


