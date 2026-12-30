---
title: "Sınıf LocalSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing.LocalSpatialReferenceSystem sınıfı. Yerel SRS, koordinatları Dünya dışındaki bir nesneyle ilişkilendirir"
type: docs
weight: 4630
url: /tr/net/aspose.gis.spatialreferencing/localspatialreferencesystem/
---
## LocalSpatialReferenceSystem class

Yerel SRS, dünyaya değil, belirli bir nesneye ilişkin koordinatları içerir.

```csharp
public class LocalSpatialReferenceSystem : SpatialReferenceSystem
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Bu SRS'yi [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) 'e dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`IsCompound`](../spatialreferencesystem/iscompound/) kullanın. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Bu SRS'yi [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) 'e dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Bu SRS'yi [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| override [AsLocal](../../aspose.gis.spatialreferencing/localspatialreferencesystem/aslocal/) { get; } | Bunu döndür. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Bu SRS'yi [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Bu SRS'yi [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/localspatialreferencesystem/dimensionscount/) { get; } | Bu SRS'deki boyut sayısı. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Eğer bu nesnenin tanımlayıcısı EPSG tanımlayıcısı ise kodunu döndürür. Aksi takdirde -1 döndürür. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/geographicdatum/) { get; } | InvalidOperationException fırlatır, çünkü Yerel SRS coğrafi datum içermez. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/hasgeographicdatum/) { get; } | `false` döndürür, çünkü Yerel SRS coğrafi datum içermez. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/localspatialreferencesystem/hasprimemeridian/) { get; } | `false` döndürür, çünkü Yerel SRS baş meridyeni içermez. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bu tanımlanabilir nesnenin tanımlayıcısı. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Bu SRS'nin birleşik (iki SRS'nin birleşimi) olup olmadığını döndürür. Birleşik SRS'de geçerli kabul edilen SRS kombinasyonları şunlardır: Geographic SRS + Vertical SRS, bu durumda birleşik SRS'nin türü Geographic olur. Projected SRS + Vertical SRS, bu durumda birleşik SRS'nin türü Projected olur. Eğer SRS kombinasyonu farklıysa, birleşik SRS'nin türü Unknown olur. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Bu SRS'nin tek (iki SRS'nin birleşimi olmayan) olup olmadığını döndürür. |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](../spatialreferencesystem/validate/) ile aynı, ancak hata mesajı döndürmez. |
| [LocalDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/localdatum/) { get; } | Ölçüm yöntemini tanımlayan datum. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Bu nesnenin adı. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/localspatialreferencesystem/primemeridian/) { get; } | InvalidOperationException fırlatır, çünkü Yerel SRS baş meridyeni içermez. |
| override [Type](../../aspose.gis.spatialreferencing/localspatialreferencesystem/type/) { get; } | Yerel'i döndür. |
| [Unit](../../aspose.gis.spatialreferencing/localspatialreferencesystem/unit/) { get; } | Bu SRS'nin birimi. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm oluşturur. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Bu SRS'nin WKT dizesi olarak temsili döndürülür. Sonuç WKT dizesi OGC 01-009 spesifikasyonuna uygun olacaktır, genellikle "WKT1" olarak adlandırılır. |
| override [GetAxis](../../aspose.gis.spatialreferencing/localspatialreferencesystem/getaxis/)(int) | Boyutu tanımlayan [`Axis`](../axis/) al. |
| override [GetUnit](../../aspose.gis.spatialreferencing/localspatialreferencesystem/getunit/)(int) | Boyutun [`Unit`](./unit/) değerini al. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/localspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Bu SRS'nin diğer SRS ile eşdeğer olup olmadığını algılar. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm oluşturur. |
| override [Validate](../../aspose.gis.spatialreferencing/localspatialreferencesystem/validate/)(out string) | Bu SRS'nin geçerli olup olmadığını belirler. Geçerlilik açıklaması için [`Validate`](../spatialreferencesystem/validate/) bakın. |

### Ayrıca Bakınız

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


