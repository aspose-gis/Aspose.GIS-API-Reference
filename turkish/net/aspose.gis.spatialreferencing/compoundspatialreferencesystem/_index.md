---
title: "Sınıf CompoundSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing.CompoundSpatialReferenceSystem sınıfı. Birleşik SRS, iki alt SRS'i birleştirir; bunların hiçbiri birleşik olamaz."
type: docs
weight: 4510
url: /tr/net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/
---
## CompoundSpatialReferenceSystem class

Bileşik SRS, iki temel SRS'yi birleştirir; bunların hiçbiri bileşik olamaz.

```csharp
public class CompoundSpatialReferenceSystem : SpatialReferenceSystem
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| override [AsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/ascompound/) { get; } | Bunu döndür. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Bu SRS'yi [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) 'e dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| override [AsGeographic](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asgeographic/) { get; } | Bu SRS'nin coğrafi temsili döndürülür. Bu birleşik SRS gerçekten bir coğrafi SRS temsil ediyorsa, sonuç üç boyutlu bir coğrafi SRS (boylam, enlem, yükseklik boyutlarıyla) olacaktır. Aksi takdirde bir istisna fırlatılır. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Bu SRS'yi [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| override [AsProjected](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asprojected/) { get; } | Bu SRS'nin projeksiyonlu temsili döndürülür. Bu birleşik SRS gerçekten bir projeksiyonlu SRS temsil ediyorsa, sonuç üç boyutlu bir projeksiyonlu SRS (X, Y, yükseklik boyutlarıyla) olacaktır. Aksi takdirde bir istisna fırlatılır. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Bu SRS'yi [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/dimensionscount/) { get; } | Boyut sayısı. Birleşik SRS için bu, alt SRS'lerin boyut sayılarının toplamıdır. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Eğer bu nesnenin tanımlayıcısı EPSG tanımlayıcısı ise kodunu döndürür. Aksi takdirde -1 döndürür. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/geographicdatum/) { get; } | Bu SRS'nin coğrafi datumunu döndür. Hem [`Head`](./head/) hem de [`Tail`](./tail/) coğrafi datum içeriyorsa - başın (head) coğrafi datumunu döndür. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasgeographicdatum/) { get; } | Birleşik SRS, alt SRS'lerden herhangi biri coğrafi datum içeriyorsa coğrafi datum taşır. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasprimemeridian/) { get; } | Birleşik SRS, alt SRS'lerden herhangi biri baş meridyeni (prime meridian) içeriyorsa baş meridyeni vardır. |
| [Head](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/head/) { get; } | İlk alt SRS. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bu tanımlanabilir nesnenin tanımlayıcısı. |
| override [IsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/iscompound/) { get; } | `true` döndürür. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Bu SRS'nin tek (iki SRS'nin birleşimi olmayan) olup olmadığını döndürür. |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](../spatialreferencesystem/validate/) ile aynı, ancak hata mesajı döndürmez. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Bu nesnenin adı. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/primemeridian/) { get; } | Bu SRS'nin baş meridyenini döndür. Hem [`Head`](./head/) hem de [`Tail`](./tail/) baş meridyenine sahipse - başın (head) baş meridyenini döndür. |
| [Tail](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/tail/) { get; } | İkinci alt SRS. |
| override [Type](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/type/) { get; } | Bu Birleşik SRS'nin türü. Bu Birleşik SRS, coğrafi ve dikey SRS'nin birleşimi ise Geographic, projeksiyonlu ve dikey SRS'nin birleşimi ise Projected olabilir. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm oluşturur. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Bu SRS'nin WKT dizesi olarak temsili döndürülür. Sonuç WKT dizesi OGC 01-009 spesifikasyonuna uygun olacaktır, genellikle "WKT1" olarak adlandırılır. |
| override [GetAxis](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getaxis/)(int) | Boyutu tanımlayan [`Axis`](../axis/) al. |
| override [GetUnit](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getunit/)(int) | Boyutun [`Unit`](../unit/) değerini al. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Bu SRS'nin diğer SRS ile eşdeğer olup olmadığını algılar. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm oluşturur. |
| override [Validate](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/validate/)(out string) | Bu SRS'nin geçerli olup olmadığını belirler. Geçerlilik açıklaması için [`Validate`](../spatialreferencesystem/validate/) bakın. |

### Ayrıca Bakınız

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


