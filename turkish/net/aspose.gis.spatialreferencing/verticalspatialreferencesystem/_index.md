---
title: "Sınıf VerticalSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing.VerticalSpatialReferenceSystem sınıfı. Dikey SRS, yükseklik koordinatlarını tanımlayan tek boyutlu bir SRS'dir"
type: docs
weight: 4760
url: /tr/net/aspose.gis.spatialreferencing/verticalspatialreferencesystem/
---
## VerticalSpatialReferenceSystem class

Dikey SRS, yükseklik koordinatlarını tanımlayan tek boyutlu bir SRS'dir.

```csharp
public class VerticalSpatialReferenceSystem : SpatialReferenceSystem
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Bu SRS'yi [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) 'e dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`IsCompound`](../spatialreferencesystem/iscompound/) kullanın. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Bu SRS'yi [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) 'e dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Bu SRS'yi [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Bu SRS'yi [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Bu SRS'yi [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| override [AsVertical](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/asvertical/) { get; } | Bu SRS'yi döndürür. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/dimensionscount/) { get; } | Dikey SRS her zaman tek boyutlu olduğundan 1 döndürür. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Eğer bu nesnenin tanımlayıcısı EPSG tanımlayıcısı ise kodunu döndürür. Aksi takdirde -1 döndürür. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/geographicdatum/) { get; } | Vertical SRS coğrafi datum içermediği için InvalidOperationException fırlatır. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasgeographicdatum/) { get; } | `false` döndürür, çünkü Vertical SRS coğrafi datum içermez. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasprimemeridian/) { get; } | `false` döndürür, çünkü Vertical SRS baş meridyeni içermez. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bu tanımlanabilir nesnenin tanımlayıcısı. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Bu SRS'nin birleşik (iki SRS'nin birleşimi) olup olmadığını döndürür. Birleşik SRS'de geçerli kabul edilen SRS kombinasyonları şunlardır: Geographic SRS + Vertical SRS, bu durumda birleşik SRS'nin türü Geographic olur. Projected SRS + Vertical SRS, bu durumda birleşik SRS'nin türü Projected olur. Eğer SRS kombinasyonu farklıysa, birleşik SRS'nin türü Unknown olur. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Bu SRS'nin tek (iki SRS'nin birleşimi olmayan) olup olmadığını döndürür. |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](../spatialreferencesystem/validate/) ile aynı, ancak hata mesajı döndürmez. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Bu nesnenin adı. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/primemeridian/) { get; } | Vertical SRS baş meridyeni içermediği için InvalidOperationException fırlatır. |
| override [Type](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/type/) { get; } | Vertical döndürür. |
| [VerticalDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticaldatum/) { get; } | Bu SRS'de kullanılan datum. |
| [VerticalUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticalunit/) { get; } | Bu SRS'de kullanılan birim. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm oluşturur. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Bu SRS'nin WKT dizesi olarak temsili döndürülür. Sonuç WKT dizesi OGC 01-009 spesifikasyonuna uygun olacaktır, genellikle "WKT1" olarak adlandırılır. |
| override [GetAxis](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getaxis/)(int) | Boyutu tanımlayan [`Axis`](../axis/) al. |
| override [GetUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getunit/)(int) | Boyutun [`Unit`](../unit/) değerini al. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Bu SRS'nin diğer SRS ile eşdeğer olup olmadığını algılar. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm oluşturur. |
| override [Validate](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/validate/)(out string) | Bu SRS'nin geçerli olup olmadığını belirler. Geçerlilik açıklaması için [`Validate`](../spatialreferencesystem/validate/) bakın. |

### Ayrıca Bakınız

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


