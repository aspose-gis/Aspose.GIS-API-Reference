---
title: "IGeometry.Crosses"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IGeometry yöntemi. Bu geometri ve belirtilen bir geometrinin kesişip kesişmediğini belirler"
type: docs
weight: 160
url: /tr/net/aspose.gis.geometries/igeometry/crosses/
---
## IGeometry.Crosses method

Bu geometri ile belirtilen bir geometrinin kesişip kesişmediğini belirler.

```csharp
public bool Crosses(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Bir geometri. |

### Dönüş Değeri

`true` eğer bu geometri başka bir geometriyi "mekansal olarak kesiyorsa". `false` aksi takdirde.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Geometrilerden biri, işlemin tamamlanamamasına neden olacak şekilde geçersiz. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) geometrilerinin eşdeğer olmadığı görülmektedir. Geometrileri aynı uzamsal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

## Açıklamalar

Bu yöntem, geometrilerin DE-9IM kesişim matrisi açısından kesişip kesişmediğini test eder. İki geometri, ortak bazı ancak tüm iç noktaları paylaşmazsa ve kesişimin boyutu en az bir geometrinin boyutundan daha küçükse birbirini keser. Yani: iki [`LineString`](../../linestring/) 'X' harfi oluşturuyorsa kesişir, bir LineString ve bir [`Polygon`](../../polygon/) LineString bir Poligonun içine giriyorsa kesişir. DE-9IM ve "mekansal olarak kesişir" ilişkisi hakkında daha fazla ayrıntı için OpenGIS Simple Features Specification'a bakın.

### Ayrıca Bakınız

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


