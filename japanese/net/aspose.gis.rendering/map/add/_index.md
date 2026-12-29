---
title: "Map.Add"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Map メソッド。デフォルトのシンボライザーで VectorMapLayer を作成し、マップに追加します。レイヤーは追加順に描画されます。"
type: docs
weight: 110
url: /ja/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

デフォルトのシンボライザーで [`VectorMapLayer`](../../vectormaplayer/) を作成し、マップに追加します。レイヤーは追加順に描画されます。

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| layer | VectorLayer | `[`VectorMapLayer`](../../vectormaplayer/)` によって表現されるベクターレイヤーです。 |
| keepOpen | Boolean | `true` は [`Map`](../) オブジェクトが破棄された後もベクターレイヤーを開いたままにします；`false` はレイヤーを破棄します。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | レイヤーは `null` です。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

`[`VectorMapLayer`](../../vectormaplayer/)` を作成してマップに追加します。レイヤーは追加順に描画されます。

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| layer | VectorLayer | `[`VectorMapLayer`](../../vectormaplayer/)` によって表現されるベクターレイヤーです。 |
| symbolizer | VectorSymbolizer | レンダリングに使用するシンボライザです。`null` の場合、デフォルトのシンボライザが使用されます。 |
| keepOpen | Boolean | `true` は [`Map`](../) オブジェクトが破棄された後もベクターレイヤーを開いたままにします；`false` はレイヤーを破棄します。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | レイヤーは `null` です。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

`[`VectorMapLayer`](../../vectormaplayer/)` を作成してマップに追加します。レイヤーは追加順に描画されます。

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| layer | VectorLayer | `[`VectorMapLayer`](../../vectormaplayer/)` によって表現されるベクターレイヤーです。 |
| symbolizer | VectorSymbolizer | レンダリングに使用するシンボライザです。`null` の場合、デフォルトのシンボライザが使用されます。 |
| labeling | Labeling | レイヤー内のフィーチャにラベル付けするための Labeling。`null` の場合、デフォルトの [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) が使用されます。 |
| keepOpen | Boolean | `true` は [`Map`](../) オブジェクトが破棄された後もレイヤーを開いたままにします。そうでなければ `false` です。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | レイヤーは `null` です。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

`[`VectorMapLayer`](../../vectormaplayer/)` を作成してマップに追加します。レイヤーは追加順に描画されます。

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| layer | VectorLayer | `[`VectorMapLayer`](../../vectormaplayer/)` によって表現されるベクターレイヤーです。 |
| symbolizer | VectorSymbolizer | レンダリングに使用するシンボライザです。`null` の場合、デフォルトのシンボライザが使用されます。 |
| labeling | Labeling | レイヤー内のフィーチャにラベル付けするための Labeling。`null` の場合、デフォルトの [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) が使用されます。 |
| defaultReferenceSystem | SpatialReferenceSystem | ソース空間参照（layer\sequence）が欠落している場合の値を指定します。デフォルトは **null** が使用されます。 |
| keepOpen | Boolean | `true` は [`Map`](../) オブジェクトが破棄された後もレイヤーを開いたままにします。そうでなければ `false` です。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | レイヤーは `null` です。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

`[`VectorMapLayer`](../../vectormaplayer/)` を作成してマップに追加します。レイヤーは追加順に描画されます。

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | `[`VectorMapLayer`](../../vectormaplayer/)` によって表現されるフィーチャシーケンスです。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | フィーチャシーケンスは `null` です。 |

### 関連項目

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

`[`VectorMapLayer`](../../vectormaplayer/)` を作成してマップに追加します。レイヤーは追加順に描画されます。

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | `[`VectorMapLayer`](../../vectormaplayer/)` によって表現されるフィーチャシーケンスです。 |
| symbolizer | VectorSymbolizer | レンダリングに使用するシンボライザです。`null` の場合、デフォルトのシンボライザが使用されます。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | フィーチャシーケンスは `null` です。 |

### 関連項目

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

`[`VectorMapLayer`](../../vectormaplayer/)` を作成してマップに追加します。レイヤーは追加順に描画されます。

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | `[`VectorMapLayer`](../../vectormaplayer/)` によって表現されるフィーチャシーケンスです。 |
| symbolizer | VectorSymbolizer | レンダリングに使用するシンボライザーです。 |
| labeling | Labeling | レイヤー内のフィーチャにラベル付けするための Labeling。`null` の場合、[`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) が使用されます。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | フィーチャシーケンスは `null` です。 |

### 関連項目

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

マップにレイヤーを追加します。レイヤーは追加順に描画されます。

```csharp
public void Add(MapLayer mapLayer)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| mapLayer | MapLayer | 追加されるレイヤーです。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |

### 関連項目

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

デフォルトのカラライザーで [`RasterMapLayer`](../../rastermaplayer/) を作成し、マップに追加します。

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| layer | RasterLayer | `[`RasterLayer`](../../../aspose.gis.raster/rasterlayer/)` によって表現されるベクターレイヤーです。 |
| colorizer | RasterColorizer | レンダリングに使用するカラライザーです。`null` の場合、デフォルトのカラライザーが使用されます。 |
| keepOpen | Boolean | `true` は [`Map`](../) オブジェクトが破棄された後もラスターレイヤーを開いたままにします；`false` はレイヤーを破棄します。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | レイヤーは `null` です。 |

### 関連項目

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


