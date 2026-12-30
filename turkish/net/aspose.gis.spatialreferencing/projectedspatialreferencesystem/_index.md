---
title: "Sınıf ProjectedSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystem sınıfı. Projected SRS, coğrafi SRS'ye bir projeksiyon uygulanmasının sonucudur. Projected SRS iki boyutlu veya üç boyutlu olabilir. Eğer projected SRS üç boyutluysa, aslında iki boyutlu projected SRS ve bir boyutlu dikey SRS'den oluşan birleşik bir SRS'dir"
type: docs
weight: 4670
url: /tr/net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/
---
## ProjectedSpatialReferenceSystem class

Projeksiyonlu SRS, coğrafi SRS'ye bir projeksiyon uygulanmasının sonucudur. Projeksiyonlu SRS iki boyutlu ya da üç boyutlu olabilir. Projeksiyonlu SRS üç boyutluysa, aslında iki boyutlu projeksiyonlu SRS ve bir boyutlu dikey SRS'den oluşan bir bileşik SRS'dir.

```csharp
public abstract class ProjectedSpatialReferenceSystem : SpatialReferenceSystem
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/angularunit/) { get; } | Bu SRS'de açısal değerler ve [`Projection`](./projection/) açısal parametreleri için kullanılan birim. [`Base`](./base/) biriminin açısal birimiyle eşleşir. |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Bu SRS'yi [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) 'e dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`IsCompound`](../spatialreferencesystem/iscompound/) kullanın. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Bu SRS'yi [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) 'e dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Bu SRS'yi [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Bu SRS'yi [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| [AsProjected](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/asprojected/) { get; } | Bunu döndür. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Bu SRS'yi [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) olarak dönüştürür. Dönüşümün mümkün olup olmadığını öğrenmek için [`Type`](../spatialreferencesystem/type/) kullanın. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/axisesorder/) { get; } | Bu SRS'deki eksenlerin sırası. Eğer bu SRS geçerli değilse ve eksen yönleri yanlışsa, Invalid döndürülür. |
| abstract [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/base/) { get; } | Bu SRS'yi elde etmek için [`Projection`](./projection/) uygulanan coğrafi SRS. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/dimensionscount/) { get; } | Bu SRS'deki boyut sayısını döndürür. Projected SRS için bu şu olabilir: iki - eğer tek bir projected SRS ise. üç - eğer bu, tek bir iki boyutlu projected SRS ve üçüncü boyutu ekleyen bir dikey SRS'den oluşan birleşik bir SRS ise. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Eğer bu nesnenin tanımlayıcısı EPSG tanımlayıcısı ise kodunu döndürür. Aksi takdirde -1 döndürür. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Bu SRS'nin coğrafi datumunu döndürür. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasgeographicdatum/) { get; } | Her zaman ana meridyeni olduğu için true döndürür. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasprimemeridian/) { get; } | Her zaman ana meridyeni olduğu için true döndürür. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bu tanımlanabilir nesnenin tanımlayıcısı. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Bu SRS'nin birleşik (iki SRS'nin birleşimi) olup olmadığını döndürür. Birleşik SRS'de geçerli kabul edilen SRS kombinasyonları şunlardır: Geographic SRS + Vertical SRS, bu durumda birleşik SRS'nin türü Geographic olur. Projected SRS + Vertical SRS, bu durumda birleşik SRS'nin türü Projected olur. Eğer SRS kombinasyonu farklıysa, birleşik SRS'nin türü Unknown olur. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Bu SRS'nin tek (iki SRS'nin birleşimi olmayan) olup olmadığını döndürür. |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](../spatialreferencesystem/validate/) ile aynı, ancak hata mesajı döndürmez. |
| abstract [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/linearunit/) { get; } | Bu SRS'de doğrusal boyutlar ve [`Projection`](./projection/) doğrusal parametreleri için kullanılan birim. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Bu nesnenin adı. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Bu SRS'nin ana meridyenini döndürür. |
| abstract [Projection](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/projection/) { get; } | Bu SRS'yi elde etmek için [`Base`](./base/) üzerine uygulanan projeksiyon. |
| [Type](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/type/) { get; } | Projected döndürür. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm oluşturur. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Bu SRS'nin WKT dizesi olarak temsili döndürülür. Sonuç WKT dizesi OGC 01-009 spesifikasyonuna uygun olacaktır, genellikle "WKT1" olarak adlandırılır. |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Boyutu tanımlayan [`Axis`](../axis/) al. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Boyutun [`Unit`](../unit/) değerini al. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Bu SRS'nin diğer SRS ile eşdeğer olup olmadığını algılar. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm oluşturur. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Bu SRS'nin geçerli olup olmadığını belirleyin. |

### Ayrıca Bakınız

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


