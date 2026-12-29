---
title: "VectorMapLayer.VectorMapLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorMapLayer コンストラクタ。デフォルトのシンボライザーで新しいインスタンスを作成します"
type: docs
weight: 10
url: /ja/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

デフォルトのシンボライザで新しいインスタンスを作成します。

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | フィーチャ シーケンス。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |

### 関連項目

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

デフォルトのシンボライザで新しいインスタンスを作成します。

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | フィーチャ シーケンス。 |
| symbolizer | VectorSymbolizer | レイヤーを描画するために使用するシンボライザー。`null` の場合、デフォルトのシンボライザーが使用されます。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |

### 関連項目

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

デフォルトのシンボライザで新しいインスタンスを作成します。

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | フィーチャ シーケンス。 |
| symbolizer | VectorSymbolizer | レイヤーを描画するために使用するシンボライザー。`null` の場合、デフォルトのシンボライザーが使用されます。 |
| labeling | Labeling | レイヤー内のフィーチャにラベル付けするための Labeling。`null` の場合、デフォルトの [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) が使用されます。 |
| defaultReferenceSystem | SpatialReferenceSystem | ソース空間参照（layer\sequence）が欠落している場合の値を指定します。デフォルトは **null** が使用されます。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |

### 関連項目

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

デフォルトのシンボライザで新しいインスタンスを作成します。

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| レイヤー | VectorLayer | ベクターレイヤー。 |
| keepOpen | Boolean | `true` は、[`VectorMapLayer`](../) オブジェクトが破棄された後にレイヤーを開いたままにします。そうでなければ `false`。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | レイヤーは `null` です。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

新しいインスタンスを作成します。

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| レイヤー | VectorLayer | ベクターレイヤー。 |
| symbolizer | VectorSymbolizer | レイヤーを描画するために使用するシンボライザー。`null` の場合、デフォルトのシンボライザーが使用されます。 |
| keepOpen | Boolean | `true` は、[`VectorMapLayer`](../) オブジェクトが破棄された後にレイヤーを開いたままにします。そうでなければ `false`。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | レイヤーは `null` です。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

新しいインスタンスを作成します。

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| レイヤー | VectorLayer | ベクターレイヤー。 |
| symbolizer | VectorSymbolizer | レイヤーを描画するために使用するシンボライザー。`null` の場合、デフォルトのシンボライザーが使用されます。 |
| labeling | Labeling | レイヤー内のフィーチャにラベル付けするための Labeling。`null` の場合、デフォルトの [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) が使用されます。 |
| keepOpen | Boolean | `true` は、[`VectorMapLayer`](../) オブジェクトが破棄された後にレイヤーを開いたままにします。そうでなければ `false`。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | レイヤーは `null` です。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

新しいインスタンスを作成します。

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| レイヤー | VectorLayer | ベクターレイヤー。 |
| symbolizer | VectorSymbolizer | レイヤーを描画するために使用するシンボライザー。`null` の場合、デフォルトのシンボライザーが使用されます。 |
| labeling | Labeling | レイヤー内のフィーチャにラベル付けするための Labeling。`null` の場合、デフォルトの [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) が使用されます。 |
| defaultReferenceSystem | SpatialReferenceSystem | ソース空間参照（layer\sequence）が欠落している場合の値を指定します。デフォルトは **null** が使用されます。 |
| keepOpen | Boolean | `true` は、[`VectorMapLayer`](../) オブジェクトが破棄された後にレイヤーを開いたままにします。そうでなければ `false`。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | レイヤーは `null` です。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


