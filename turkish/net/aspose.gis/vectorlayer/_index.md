---
title: "Sınıf VectorLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.VectorLayer sınıfı. Bir vektör katmanı temsil eder. Vektör katmanı, bir dosyada depolanan coğrafi özelliklerin bir koleksiyonudur"
type: docs
weight: 5050
url: /tr/net/aspose.gis/vectorlayer/
---
## VectorLayer class

Bir vektör katmanı temsil eder. Vektör katmanı, bir dosyada depolanan coğrafi özelliklerin bir koleksiyonudur.

```csharp
public abstract class VectorLayer : FeaturesSequence, IDisposable
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| override [Attributes](../../aspose.gis/vectorlayer/attributes/) { get; } | `VectorLayer` içindeki özellikler için özel öznitelik koleksiyonunu alır. |
| virtual [Count](../../aspose.gis/vectorlayer/count/) { get; } | Bu katmandaki özellik sayısını alır. |
| abstract [Driver](../../aspose.gis/vectorlayer/driver/) { get; } | Bu katmanı oluşturan [`Driver`](./driver/) öğesini alır. |
| abstract [GeometryType](../../aspose.gis/vectorlayer/geometrytype/) { get; } | Katman için geometri tipini alır. |
| virtual [Item](../../aspose.gis/vectorlayer/item/) { get; } | Belirtilen indeksteki [`Feature`](../feature/) öğesini alır. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Bu özellik dizisinin uzamsal referans sistemini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [Create](../../aspose.gis/vectorlayer/create/#create)(AbstractPath, FileDriver) | Katmanı oluşturur ve yeni özellikler eklemek için açar. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_4)(string, FileDriver) | Katmanı oluşturur ve yeni özellikler eklemek için açar. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Katmanı oluşturur ve yeni özellikler eklemek için açar. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_3)(AbstractPath, FileDriver, SpatialReferenceSystem) | Katmanı oluşturur ve ekleme için açar. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_5)(string, FileDriver, DriverOptions) | Katmanı oluşturur ve yeni özellikler eklemek için açar. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_7)(string, FileDriver, SpatialReferenceSystem) | Katmanı oluşturur ve ekleme için açar. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_2)(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) | Katmanı oluşturur ve ekleme için açar. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_6)(string, FileDriver, DriverOptions, SpatialReferenceSystem) | Katmanı oluşturur ve ekleme için açar. |
| static [Open](../../aspose.gis/vectorlayer/open/#open)(AbstractPath, FileDriver) | Katmanı okuma için aç. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_2)(string, FileDriver) | Katmanı okuma için aç. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Katmanı okuma için aç. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_3)(string, FileDriver, DriverOptions) | Katmanı okuma için aç. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add)(Feature) | `VectorLayer`'ın [`Driver`](./driver/) tarafından destekleniyorsa, katmana yeni bir özellik ekler. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add_1)(Feature, IFeatureStyle) | `VectorLayer`'ın [`Driver`](./driver/) tarafından destekleniyorsa, belirtilen stile sahip yeni bir özelliği katmana ekler. |
| [AsInMemory](../../aspose.gis/vectorlayer/asinmemory/)() | InMemory formatında bir katman klonu oluştur. |
| [ConstructFeature](../../aspose.gis/vectorlayer/constructfeature/)() | Bu katmanın öznitelik koleksiyonuyla eşleşen özniteliklere sahip yeni bir özellik oluşturur (ancak katmana eklemez). Özellik için veri ayarlamayı tamamladığınızda, özelliği katmana eklemek için [`Add`](./add/) kullanın. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes)(FeaturesSequence) | Diğer `VectorLayer`'ın özniteliklerini buna kopyalar. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes_1)(FeaturesSequence, IAttributesConverter) | Diğer `VectorLayer`'ın özniteliklerini buna kopyalar. |
| [Dispose](../../aspose.gis/vectorlayer/dispose/)() | `VectorLayer` tarafından kullanılan kaynakları serbest bırakır. |
| override [Equals](../../aspose.gis/vectorlayer/equals/)(object) | Belirtilen nesnenin geçerli nesneye eşit olup olmadığını belirler. |
| virtual [FindIndex](../../aspose.gis/vectorlayer/findindex/)(Func&lt;Feature, bool&gt;) | Koşula göre bir [`Feature`](../feature/) indeksini arıyor. |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Koleksiyon içinde yineleme yapan bir enumerator döndürür. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Bu katmanın uzamsal kapsamını alır. |
| [Join](../../aspose.gis/vectorlayer/join/)(VectorLayer, JoinOptions) | Bir katmanı mevcut katmana birleştirir. |
| [JoinByGeometry](../../aspose.gis/vectorlayer/joinbygeometry/)(VectorLayer, JoinByGeometryOptions) | Bir katmanı geometriye göre mevcut katmana birleştirir. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto)(IPoint) | Sağlanan noktaya en yakın özelliği alır. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto_1)(double, double) | Sağlanan koordinata en yakın özelliği alır. |
| virtual [RemoveAt](../../aspose.gis/vectorlayer/removeat/)(int) | Belirtilen indeksteki [`Feature`](../feature/) öğesini kaldır. |
| virtual [ReplaceAt](../../aspose.gis/vectorlayer/replaceat/)(int, Feature) | Belirtilen indeksteki [`Feature`](../feature/) öğesini değiştir. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver) | Özellik dizisini katmana kaydeder. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver) | Özellik dizisini katmana kaydeder. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver, SavingOptions) | Özellik dizisini katmana kaydeder. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver, SavingOptions) | Özellik dizisini katmana kaydeder. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Özellikleri geometri türüne göre böl. |
| virtual [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex)(AbstractPath, string, bool) | Özellik değeriyle filtreleme işlemlerini hızlandırmak için özellik indeksi yükler, [`WhereGreater`](../featuressequence/wheregreater/) gibi filtre yöntemlerinde. İndeks mevcut değilse önce oluşturur. *forceRebuild* kullanarak indeksi yeniden oluşturmayı zorlayabilirsiniz. |
| [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex_1)(string, string, bool) | Özellik değeriyle filtreleme işlemlerini hızlandırmak için özellik indeksi yükler, [`WhereGreater`](../featuressequence/wheregreater/) gibi filtre yöntemlerinde. İndeks mevcut değilse önce oluşturur. *forceRebuild* kullanarak indeksi yeniden oluşturmayı zorlayabilirsiniz. |
| virtual [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex)(AbstractPath, bool) | Özellik değeriyle filtreleme işlemlerini hızlandırmak için mekânsal indeks yükler, [`WhereIntersects`](../featuressequence/whereintersects/) ve [`NearestTo`](./nearestto/) gibi filtre yöntemlerinde. İndeks mevcut değilse önce oluşturur. *forceRebuild* kullanarak indeksi yeniden oluşturmayı zorlayabilirsiniz. |
| [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex_1)(string, bool) | Özellik değeriyle filtreleme işlemlerini hızlandırmak için mekânsal indeks yükler, [`WhereIntersects`](../featuressequence/whereintersects/) ve [`NearestTo`](./nearestto/) gibi filtre yöntemlerinde. İndeks mevcut değilse önce oluşturur. *forceRebuild* kullanarak indeksi yeniden oluşturmayı zorlayabilirsiniz. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Sağlanan değere eşit özellik değerine sahip öğeleri seçer. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Sağlanan değerden büyük özellik değerine sahip öğeleri seçer. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Sağlanan değere eşit veya daha büyük özellik değerine sahip öğeleri seçer. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(Extent) | Özellikleri kapsamına göre filtreler. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(FeaturesSequence) | Diğer özellik dizisindeki tüm geometrilerin birleşimine göre özellikleri filtreler. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(IGeometry) | Sağlanan geometriye göre özellikleri filtreler. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Seçim kriterlerini linq kullanarak tek bir sorguya birleştirir. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Sağlanan değere eşit olmayan özellik değerine sahip öğeleri seçer. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Özelliği null olmayan öğeleri seçer. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Özelliği null olan öğeleri seçer. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Özelliği ayarlanmış olan öğeleri seçer. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Sağlanan değerden küçük özellik değerine sahip öğeleri seçer. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Sağlanan değere eşit veya daha küçük özellik değerine sahip öğeleri seçer. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Belirtilen özelliğin ayarlanmadığı öğeleri seçer. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert)(AbstractPath, FileDriver, AbstractPath, FileDriver) | Bir katmanı farklı bir formata dönüştür. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_2)(string, FileDriver, string, FileDriver) | Bir katmanı farklı bir formata dönüştür. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_1)(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) | Bir katmanı farklı bir formata dönüştür. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_3)(string, FileDriver, string, FileDriver, ConversionOptions) | Bir katmanı farklı bir formata dönüştür. |

### Ayrıca Bakınız

* class [FeaturesSequence](../featuressequence/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


