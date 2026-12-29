---
title: "InMemoryDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "InMemoryDriver メソッド。レイヤーを作成し、新しいフィーチャを追加できるように開きます"
type: docs
weight: 40
url: /ja/net/aspose.gis.formats.inmemory/inmemorydriver/createlayer/
---
## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

レイヤーを作成し、新しいフィーチャの追加用に開きます。

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../../../aspose.gis/vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | レイヤーはすでに存在します。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [InMemoryDriver](../)
* namespace [Aspose.Gis.Formats.InMemory](../../inmemorydriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(FeaturesSequence) {#createlayer_5}

フィーチャーシーケンスからレイヤーを作成し、新しいフィーチャーを追加できるように開きます。

```csharp
public VectorLayer CreateLayer(FeaturesSequence featuresSequence)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | フィーチャ シーケンス。 |

### 戻り値

[`VectorLayer`](../../../aspose.gis/vectorlayer/) のインスタンスです。

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [InMemoryDriver](../)
* namespace [Aspose.Gis.Formats.InMemory](../../inmemorydriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_6}

レイヤーを作成し、新しいフィーチャの追加用に開きます。

```csharp
public VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../../../aspose.gis/vectorlayer/) のインスタンスです。

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [InMemoryDriver](../)
* namespace [Aspose.Gis.Formats.InMemory](../../inmemorydriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer() {#createlayer}

レイヤーを作成し、新しいフィーチャの追加用に開きます。

```csharp
public VectorLayer CreateLayer()
```

### 戻り値

[`VectorLayer`](../../../aspose.gis/vectorlayer/) のインスタンスです。

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [InMemoryDriver](../)
* namespace [Aspose.Gis.Formats.InMemory](../../inmemorydriver/)
* assembly [Aspose.GIS](../../../)


