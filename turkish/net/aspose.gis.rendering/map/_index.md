---
title: "Sınıf Map"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Rendering.Map sınıfı. Map, Renderer aracılığıyla birbirinin üzerine renderlenebilen katmanların bir koleksiyonudur."
type: docs
weight: 4170
url: /tr/net/aspose.gis.rendering/map/
---
## Map class

Map, [`Renderer`](../renderer/) aracılığıyla birbirinin üzerine renderlenebilen katmanların bir koleksiyonudur.

```csharp
public class Map : IDisposable, IReadOnlyList<MapLayer>
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Map](map/#constructor)() | `Map` sınıfının yeni bir örneğini oluşturur. |
| [Map](map/#constructor_1)(Measurement, Measurement) | `Map` sınıfının yeni bir örneğini oluşturur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [BackgroundColor](../../aspose.gis.rendering/map/backgroundcolor/) { get; set; } | Haritanın arka plan rengi. Varsayılan olarak Şeffaf. |
| [Count](../../aspose.gis.rendering/map/count/) { get; } | Haritadaki katman sayısını alır. |
| [Extent](../../aspose.gis.rendering/map/extent/) { get; set; } | Renderlenecek haritanın sınırlarını belirtir. `null` olarak ayarlanırsa, kapsam, tüm katmanlardaki tüm geometrileri içerecek şekilde renderleme sırasında hesaplanır. |
| [Height](../../aspose.gis.rendering/map/height/) { get; set; } | Haritanın görsel yüksekliği. |
| [Item](../../aspose.gis.rendering/map/item/) { get; } | Belirtilen indeksteki katmanı alır. |
| [Padding](../../aspose.gis.rendering/map/padding/) { get; set; } | Kapsama eklemek için dolgu miktarını belirtir. |
| [Resolution](../../aspose.gis.rendering/map/resolution/) { get; set; } | Bu haritayı renderlemek ve [`Measurement`](../measurement/) arasında dönüştürmek için kullanılacak çözünürlük. Varsayılan değer 96. |
| [SpatialReferenceSystem](../../aspose.gis.rendering/map/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](./spatialreferencesystem/) haritanın. |
| [Width](../../aspose.gis.rendering/map/width/) { get; set; } | Haritanın görsel genişliği. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Add](../../aspose.gis.rendering/map/add/#add)(FeaturesSequence) | Haritaya bir [`VectorMapLayer`](../vectormaplayer/) oluşturur ve ekler. Katmanlar ekleme sırasına göre işlenir. |
| [Add](../../aspose.gis.rendering/map/add/#add_4)(MapLayer) | Haritaya bir katman ekler. Katmanlar ekleme sırasına göre işlenir. |
| [Add](../../aspose.gis.rendering/map/add/#add_1)(FeaturesSequence, VectorSymbolizer) | Haritaya bir [`VectorMapLayer`](../vectormaplayer/) oluşturur ve ekler. Katmanlar ekleme sırasına göre işlenir. |
| [Add](../../aspose.gis.rendering/map/add/#add_8)(VectorLayer, bool) | Varsayılan sembolleyici ile bir [`VectorMapLayer`](../vectormaplayer/) oluşturur ve haritaya ekler. Katmanlar ekleme sırasına göre işlenir. |
| [Add](../../aspose.gis.rendering/map/add/#add_2)(FeaturesSequence, VectorSymbolizer, Labeling) | Haritaya bir [`VectorMapLayer`](../vectormaplayer/) oluşturur ve ekler. Katmanlar ekleme sırasına göre işlenir. |
| [Add](../../aspose.gis.rendering/map/add/#add_3)(RasterLayer, RasterColorizer, bool) | Varsayılan renkleyici ile bir [`RasterMapLayer`](../rastermaplayer/) oluşturur ve haritaya ekler. |
| [Add](../../aspose.gis.rendering/map/add/#add_7)(VectorLayer, VectorSymbolizer, bool) | Haritaya bir [`VectorMapLayer`](../vectormaplayer/) oluşturur ve ekler. Katmanlar ekleme sırasına göre işlenir. |
| [Add](../../aspose.gis.rendering/map/add/#add_6)(VectorLayer, VectorSymbolizer, Labeling, bool) | Haritaya bir [`VectorMapLayer`](../vectormaplayer/) oluşturur ve ekler. Katmanlar ekleme sırasına göre işlenir. |
| [Add](../../aspose.gis.rendering/map/add/#add_5)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Haritaya bir [`VectorMapLayer`](../vectormaplayer/) oluşturur ve ekler. Katmanlar ekleme sırasına göre işlenir. |
| [Dispose](../../aspose.gis.rendering/map/dispose/)() | Kaynakları serbest bırakır. |
| [GetEnumerator](../../aspose.gis.rendering/map/getenumerator/)() | Haritadaki katmanlar arasında yineleme yapan bir enumerator döndürür. |
| [Render](../../aspose.gis.rendering/map/render/#render)(AbstractPath, Renderer) | Haritayı bir dosyaya render eder. |
| [Render](../../aspose.gis.rendering/map/render/#render_1)(string, Renderer) | Haritayı bir dosyaya render eder. |

### Ayrıca Bakınız

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


