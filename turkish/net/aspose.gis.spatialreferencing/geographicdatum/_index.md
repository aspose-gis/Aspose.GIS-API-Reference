---
title: "Sınıf GeographicDatum"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing.GeographicDatum sınıfı. Geographic datum, boylam ve enlemi yeryüzündeki belirli bir konuma ilişkilendirir"
type: docs
weight: 4570
url: /tr/net/aspose.gis.spatialreferencing/geographicdatum/
---
## GeographicDatum class

Coğrafi datum, uzunluk ve enlemi dünyadaki belirli bir konumla ilişkilendirir.

```csharp
public class GeographicDatum : IdentifiableObject
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [GeographicDatum](geographicdatum/)(string, Ellipsoid, BursaWolfParameters, Identifier) | Yeni bir örnek oluşturur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| static [Etrs89](../../aspose.gis.spatialreferencing/geographicdatum/etrs89/) { get; } | ETRS 89 datum. |
| static [Nad83](../../aspose.gis.spatialreferencing/geographicdatum/nad83/) { get; } | NAD 83 datum. |
| static [Osgb36](../../aspose.gis.spatialreferencing/geographicdatum/osgb36/) { get; } | OSGB 1936 datum. |
| static [Wgs72](../../aspose.gis.spatialreferencing/geographicdatum/wgs72/) { get; } | WGS 72 datum. |
| static [Wgs84](../../aspose.gis.spatialreferencing/geographicdatum/wgs84/) { get; } | WGS 84 datum. |
| [Ellipsoid](../../aspose.gis.spatialreferencing/geographicdatum/ellipsoid/) { get; } | Ellipsoid, bu datumda Dünya'yı yaklaşık olarak temsil etmek için kullanılır. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Eğer bu nesnenin tanımlayıcısı EPSG tanımlayıcısı ise kodunu döndürür. Aksi takdirde -1 döndürür. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bu tanımlanabilir nesnenin tanımlayıcısı. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Bu nesnenin adı. |
| [ToWgs84Parameters](../../aspose.gis.spatialreferencing/geographicdatum/towgs84parameters/) { get; } | BursaWolfParamters, bu datumdaki koordinatları WGS84 datumundaki koordinatlara dönüştürmek için kullanılabilir. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum) | İki datumun eşdeğer olup olmadığını belirler. Eşdeğer datumların aynı koordinatları, Dünya üzerindeki aynı yeri eşleştirir. Eşdeğer datumların bazı parametreleri farklı olabilir, örneğin [`Name`](../identifiableobject/name/). |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum, GeographicDatum) | İki datumun eşdeğer olup olmadığını belirler. Eşdeğer datumların aynı koordinatları, Dünya üzerindeki aynı yeri eşleştirir. Eşdeğer datumların bazı parametreleri farklı olabilir, örneğin [`Name`](../identifiableobject/name/). |

### Ayrıca Bakınız

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


