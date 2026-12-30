---
title: "FeaturesSequence sınıfı"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.FeaturesSequence sınıfı. FeaturesSequence, bir vektör özelliği kümesini temsil eder."
type: docs
weight: 1660
url: /tr/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence` bir dizi vektör özelliğini temsil eder.

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | Bu [`VectorLayer`](../vectorlayer/) içindeki özellikler için özel öznitelik koleksiyonunu alır. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Bu özellik dizisinin uzamsal referans sistemini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Koleksiyon içinde yineleme yapan bir enumerator döndürür. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Bu katmanın uzamsal kapsamını alır. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | Özellik dizisini katmana kaydeder. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | Özellik dizisini katmana kaydeder. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | Özellik dizisini katmana kaydeder. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | Özellik dizisini katmana kaydeder. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Özellikleri geometri türüne göre böl. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Sağlanan değere eşit özellik değerine sahip öğeleri seçer. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Sağlanan değerden büyük özellik değerine sahip öğeleri seçer. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Sağlanan değere eşit veya daha büyük özellik değerine sahip öğeleri seçer. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | Özellikleri kapsamına göre filtreler. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | Diğer özellik dizisindeki tüm geometrilerin birleşimine göre özellikleri filtreler. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | Sağlanan geometriye göre özellikleri filtreler. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Seçim kriterlerini linq kullanarak tek bir sorguya birleştirir. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Sağlanan değere eşit olmayan özellik değerine sahip öğeleri seçer. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Özelliği null olmayan öğeleri seçer. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Özelliği null olan öğeleri seçer. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Özelliği ayarlanmış olan öğeleri seçer. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Sağlanan değerden küçük özellik değerine sahip öğeleri seçer. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Sağlanan değere eşit veya daha küçük özellik değerine sahip öğeleri seçer. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Belirtilen özelliğin ayarlanmadığı öğeleri seçer. |

### Ayrıca Bakınız

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


