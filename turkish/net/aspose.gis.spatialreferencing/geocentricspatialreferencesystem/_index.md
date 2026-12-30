---
title: "Sınıf GeocentricSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing.GeocentricSpatialReferenceSystem sınıfı. Geocentric SRS, kökeni Dünya merkezinde olan 3 boyutlu kartesyen bir SRS'dir."
type: docs
weight: 4540
url: /tr/net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem/
---
## GeocentricSpatialReferenceSystem class

Geocentric SRS, dünya merkezinde bir başlangıç noktasına sahip 3 boyutlu Kartezyen SRS'dir.

```csharp
public class GeocentricSpatialReferenceSystem : SpatialReferenceSystem
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Bu SRS'yi [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) 'e dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`IsCompound`](../spatialreferencesystem/iscompound/) kullanın. |
| override [AsGeocentric](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/asgeocentric/) { get; } | Bunu döndür. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Bu SRS'yi [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Bu SRS'yi [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Bu SRS'yi [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Bu SRS'yi [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| [AxisesOrder](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/axisesorder/) { get; } | Bu SRS'deki eksenlerin sırası. Eğer bu SRS geçerli değilse ve eksen yönleri yanlışsa, Invalid döndürülür. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/dimensionscount/) { get; } | Geocentric SRS her zaman üç boyutlu olduğu için 3 döndürür. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Eğer bu nesnenin tanımlayıcısı EPSG tanımlayıcısı ise kodunu döndürür. Aksi takdirde -1 döndürür. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/geographicdatum/) { get; } | Bu SRS'nin coğrafi datumunu döndürür. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasgeographicdatum/) { get; } | `true` döndürür, çünkü geocentric SRS her zaman coğrafi datum içerir. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasprimemeridian/) { get; } | `true` döndürür, çünkü geocentric SRS her zaman baş meridyeni içerir. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bu tanımlanabilir nesnenin tanımlayıcısı. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Bu SRS'nin birleşik (iki SRS'nin birleşimi) olup olmadığını döndürür. Birleşik SRS'de geçerli kabul edilen SRS kombinasyonları şunlardır: Geographic SRS + Vertical SRS, bu durumda birleşik SRS'nin türü Geographic olur. Projected SRS + Vertical SRS, bu durumda birleşik SRS'nin türü Projected olur. Eğer SRS kombinasyonu farklıysa, birleşik SRS'nin türü Unknown olur. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Bu SRS'nin tek (iki SRS'nin birleşimi olmayan) olup olmadığını döndürür. |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](../spatialreferencesystem/validate/) ile aynı, ancak hata mesajı döndürmez. |
| [LinearUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/linearunit/) { get; } | Bu SRS'de kullanılan birim. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Bu nesnenin adı. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/primemeridian/) { get; } | Bu SRS'nin baş meridyenini döndürür. |
| override [Type](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/type/) { get; } | Geocentric döndürür. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm oluşturur. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Bu SRS'nin WKT dizesi olarak temsili döndürülür. Sonuç WKT dizesi OGC 01-009 spesifikasyonuna uygun olacaktır, genellikle "WKT1" olarak adlandırılır. |
| override [GetAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getaxis/)(int) | Boyutu tanımlayan [`Axis`](../axis/) al. |
| override [GetUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getunit/)(int) | Boyutun [`Unit`](../unit/) değerini al. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Bu SRS'nin diğer SRS ile eşdeğer olup olmadığını algılar. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm oluşturur. |
| override [Validate](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/validate/)(out string) | Bu SRS'nin geçerli olup olmadığını belirler. Geçerlilik açıklaması için [`Validate`](../spatialreferencesystem/validate/) bakın. |

### Ayrıca Bakınız

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


