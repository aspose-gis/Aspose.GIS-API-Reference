---
title: "Map.Add"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Map yöntemi. Varsayılan sembolleyici ile bir VectorMapLayer oluşturur ve haritaya ekler. Katmanlar ekleme sırasına göre işlenir."
type: docs
weight: 110
url: /tr/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

Varsayılan sembolleyici ile bir [`VectorMapLayer`](../../vectormaplayer/) oluşturur ve haritaya ekler. Katmanlar ekleme sırasına göre işlenir.

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| layer | VectorLayer | [`VectorMapLayer`](../../vectormaplayer/) tarafından temsil edilecek bir vektör katmanı. |
| keepOpen | Boolean | `true` vektör katmanını [`Map`](../) nesnesi yok edildikten sonra açık bırakmak için; `false` katmanı yok etmek için. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Katman `null`. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

Haritaya bir [`VectorMapLayer`](../../vectormaplayer/) oluşturur ve ekler. Katmanlar ekleme sırasına göre işlenir.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| layer | VectorLayer | [`VectorMapLayer`](../../vectormaplayer/) tarafından temsil edilecek bir vektör katmanı. |
| symbolizer | VectorSymbolizer | Renderleme için kullanılacak bir sembolleyici. `null` ise, varsayılan sembolleyici kullanılır. |
| keepOpen | Boolean | `true` vektör katmanını [`Map`](../) nesnesi yok edildikten sonra açık bırakmak için; `false` katmanı yok etmek için. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Katman `null`. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

Haritaya bir [`VectorMapLayer`](../../vectormaplayer/) oluşturur ve ekler. Katmanlar ekleme sırasına göre işlenir.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| layer | VectorLayer | [`VectorMapLayer`](../../vectormaplayer/) tarafından temsil edilecek bir vektör katmanı. |
| symbolizer | VectorSymbolizer | Renderleme için kullanılacak bir sembolleyici. `null` ise, varsayılan sembolleyici kullanılır. |
| labeling | Labeling | Katmandaki öznitelikleri etiketlemek için kullanılacak etiketleme. `null` ise, varsayılan [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) kullanılacaktır. |
| keepOpen | Boolean | `true` katmanı [`Map`](../) nesnesi yok edildikten sonra açık bırakmak için; aksi takdirde `false`. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Katman `null`. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

Haritaya bir [`VectorMapLayer`](../../vectormaplayer/) oluşturur ve ekler. Katmanlar ekleme sırasına göre işlenir.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| layer | VectorLayer | [`VectorMapLayer`](../../vectormaplayer/) tarafından temsil edilecek bir vektör katmanı. |
| symbolizer | VectorSymbolizer | Renderleme için kullanılacak bir sembolleyici. `null` ise, varsayılan sembolleyici kullanılır. |
| labeling | Labeling | Katmandaki öznitelikleri etiketlemek için kullanılacak etiketleme. `null` ise, varsayılan [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) kullanılacaktır. |
| defaultReferenceSystem | SpatialReferenceSystem | Eksikse kaynak uzamsal referans (layer\sequence) için bir değer belirtir. Varsayılan olarak **null** kullanılacaktır. |
| keepOpen | Boolean | `true` katmanı [`Map`](../) nesnesi yok edildikten sonra açık bırakmak için; aksi takdirde `false`. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Katman `null`. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

Haritaya bir [`VectorMapLayer`](../../vectormaplayer/) oluşturur ve ekler. Katmanlar ekleme sırasına göre işlenir.

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | [`VectorMapLayer`](../../vectormaplayer/) tarafından temsil edilecek bir öznitelik dizisi. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Öznitelik dizisi `null`. |

### Ayrıca Bakınız

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

Haritaya bir [`VectorMapLayer`](../../vectormaplayer/) oluşturur ve ekler. Katmanlar ekleme sırasına göre işlenir.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | [`VectorMapLayer`](../../vectormaplayer/) tarafından temsil edilecek bir öznitelik dizisi. |
| symbolizer | VectorSymbolizer | Renderleme için kullanılacak bir sembolleyici. `null` ise, varsayılan sembolleyici kullanılır. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Öznitelik dizisi `null`. |

### Ayrıca Bakınız

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

Haritaya bir [`VectorMapLayer`](../../vectormaplayer/) oluşturur ve ekler. Katmanlar ekleme sırasına göre işlenir.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | [`VectorMapLayer`](../../vectormaplayer/) tarafından temsil edilecek bir öznitelik dizisi. |
| symbolizer | VectorSymbolizer | İşleme için kullanılacak bir sembolleyici. |
| labeling | Labeling | Katmandaki öznitelikleri etiketlemek için kullanılacak etiketleme. `null` ise, [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) kullanılacaktır. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Öznitelik dizisi `null`. |

### Ayrıca Bakınız

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

Haritaya bir katman ekler. Katmanlar ekleme sırasına göre işlenir.

```csharp
public void Add(MapLayer mapLayer)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| mapLayer | MapLayer | Eklenecek katman. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |

### Ayrıca Bakınız

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

Varsayılan renkleyici ile bir [`RasterMapLayer`](../../rastermaplayer/) oluşturur ve haritaya ekler.

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| layer | RasterLayer | [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) tarafından temsil edilecek bir vektör katmanı. |
| renklendirici | RasterColorizer | İşleme için kullanılacak bir renkleyici. `null` ise, varsayılan renkleyici kullanılır. |
| keepOpen | Boolean | `true` raster katmanını [`Map`](../) nesnesi yok edildikten sonra açık bırakmak için; `false` katmanı yok etmek için. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Katman `null`. |

### Ayrıca Bakınız

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


