---
title: "Sınıf SpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystem sınıfı. Uzamsal referans sistemi, koordinatları Dünya üzerindeki yerlere eşler. Farklı SRS tipleri vardır, Type bölümüne bakın. Ayrıca, SRS tipi Geographic veya Projected ise, SRS birleşik veya tek olabilir, IsCompound bölümüne bakın."
type: docs
weight: 4700
url: /tr/net/aspose.gis.spatialreferencing/spatialreferencesystem/
---
## SpatialReferenceSystem class

Uzamsal referans sistemi, koordinatları Dünya üzerindeki yerlere eşler. Farklı SRS tipleri vardır, bkz. [`Type`](./type/). Ayrıca, SRS tipi Geographic veya Projected ise, SRS birleşik veya tek olabilir, bkz. [`IsCompound`](./iscompound/).

```csharp
public abstract class SpatialReferenceSystem : IdentifiableObject
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Bu SRS'yi [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`IsCompound`](./iscompound/) kullanın. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Bu SRS'yi [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](./type/) kullanın. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Bu SRS'yi [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](./type/) kullanın. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Bu SRS'yi [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](./type/) kullanın. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Bu SRS'yi [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](./type/) kullanın. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Bu SRS'yi [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](./type/) kullanın. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/spatialreferencesystem/dimensionscount/) { get; } | Bu SRS'deki boyut sayısını döndürür. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Eğer bu nesnenin tanımlayıcısı EPSG tanımlayıcısı ise kodunu döndürür. Aksi takdirde -1 döndürür. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Bu SRS'nin coğrafi datumunu döndürür. |
| abstract [HasGeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasgeographicdatum/) { get; } | Bu SRS'nin coğrafi datum içerip içermediğini belirler. Bu, her coğrafi, projeksiyon ve geocentric SRS için doğrudur. |
| abstract [HasPrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasprimemeridian/) { get; } | Bu SRS'nin baş meridyenine sahip olup olmadığını döndürür. Bu, her coğrafi, projeksiyon ve geocentric SRS için doğrudur. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bu tanımlanabilir nesnenin tanımlayıcısı. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Bu SRS'nin birleşik (iki SRS'nin birleşimi) olup olmadığını döndürür. Birleşik SRS'de geçerli kabul edilen SRS kombinasyonları şunlardır: Geographic SRS + Vertical SRS, bu durumda birleşik SRS'nin türü Geographic olur. Projected SRS + Vertical SRS, bu durumda birleşik SRS'nin türü Projected olur. Eğer SRS kombinasyonu farklıysa, birleşik SRS'nin türü Unknown olur. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Bu SRS'nin tek (iki SRS'nin birleşimi olmayan) olup olmadığını döndürür. |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Aynı [`Validate`](./validate/) gibi, ancak hata mesajı döndürmez. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Bu nesnenin adı. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Bu SRS'nin ana meridyenini döndürür. |
| abstract [Type](../../aspose.gis.spatialreferencing/spatialreferencesystem/type/) { get; } | Bu SRS'nin tipini alır, bakınız [`SpatialReferenceSystemType`](../spatialreferencesystemtype/). |
| static [Etrs89](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89/) { get; } | ETRS 89 (EPSG:4258) uzamsal referans sistemi. |
| static [Etrs89LambertAzimuthalEqualArea](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertazimuthalequalarea/) { get; } | ETRS 89 / ETRS Lambert Azimutal Eşit Alan (EPSG:3035) uzamsal referans sistemi. |
| static [Etrs89LambertConformalConic](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertconformalconic/) { get; } | ETRS 89 / Lambert Konformal Konik (EPSG:3034) uzamsal referans sistemi. |
| static [Nad83](../../aspose.gis.spatialreferencing/spatialreferencesystem/nad83/) { get; } | NAD 83 (EPSG:4269) uzamsal referans sistemi. |
| static [Osgb36](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36/) { get; } | OSGB 36 (EPSG:4277) uzamsal referans sistemi. |
| static [Osgb36BritishNationalGrid](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36britishnationalgrid/) { get; } | OSGB 36 / Britanya Ulusal Izgarası (EPSG:27700) uzamsal referans sistemi. |
| static [WebMercator](../../aspose.gis.spatialreferencing/spatialreferencesystem/webmercator/) { get; } | Web Mercator (EPSG:3857) uzamsal referans sistemi. |
| static [Wgs72](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs72/) { get; } | WGS 72 (EPSG:4322) uzamsal referans sistemi. |
| static [Wgs84](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs84/) { get; } | WGS 84 (EPSG:4326) uzamsal referans sistemi. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [CreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/)(int) | Belirtilen EPSG koduna dayalı bir uzamsal referans sistemi oluştur. |
| static [CreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/)(string) | Yeni bir `SpatialReferenceSystem` oluşturur, WKT (Well-Known Text) dizesine dayanarak. |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm oluşturur. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Bu SRS'nin WKT dizesi olarak temsili döndürülür. Sonuç WKT dizesi OGC 01-009 spesifikasyonuna uygun olacaktır, genellikle "WKT1" olarak adlandırılır. |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Boyutu tanımlayan [`Axis`](../axis/) al. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Boyutun [`Unit`](../unit/) değerini al. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Bu SRS'nin diğer SRS ile eşdeğer olup olmadığını algılar. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm oluşturur. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Bu SRS'nin geçerli olup olmadığını belirleyin. |
| static [CreateCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/)(string, SpatialReferenceSystem, SpatialReferenceSystem, Identifier) | Bileşik SRS oluştur. |
| static [CreateGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeocentric/)(GeocentricSpatialReferenceSystemParameters, Identifier) | Özel parametrelerden jeosantrik SRS oluştur. |
| static [CreateGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeographic/)(GeographicSpatialReferenceSystemParameters, Identifier) | Özel parametrelerden coğrafi SRS oluştur. |
| static [CreateLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/)(string, LocalDatum, Unit, ICollection&lt;Axis&gt;, Identifier) | Yerel Uzamsal Referans Sistemi oluştur. |
| static [CreateProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/)(ProjectedSpatialReferenceSystemParameters, Identifier) | Özel parametrelerden projeksiyonlu SRS oluştur. |
| static [CreateVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/)(string, VerticalDatum, Unit, Axis, Identifier) | Dikey SRS oluştur. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem, SpatialReferenceSystem) | İki SRS'nin eşdeğer olup olmadığını belirler. Eşdeğer SRS'lerin aynı koordinatları, Dünya üzerindeki aynı yeri gösterir. Eşdeğer SRS'lerin bazı parametreleri farklı olabilir, örneğin [`Name`](../identifiableobject/name/). |
| static [TryCreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/)(int, out SpatialReferenceSystem) | Belirtilen EPSG koduna dayalı bir uzamsal referans sistemi oluştur. |
| static [TryCreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromwkt/)(string, out SpatialReferenceSystem) | Yeni bir `SpatialReferenceSystem` oluşturur, WKT (Well-Known Text) dizesine dayanarak. |

### Ayrıca Bakınız

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


