---
title: "ShapefileDriver.EditLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "ShapefileDriver メソッド。 編集用にレイヤーを開きます"
type: docs
weight: 50
url: /ja/net/aspose.gis.formats.shapefile/shapefiledriver/editlayer/
---
## EditLayer(AbstractPath, DriverOptions) {#editlayer}

レイヤーを編集用に開きます。

```csharp
public override VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |

### 戻り値

[`VectorLayer`](../../../aspose.gis/vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../../aspose.gis/gisexception/) | ファイルからフィーチャを読み取る際のエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(string, ShapefileOptions) {#editlayer_3}

レイヤーを編集用に開きます。

```csharp
public VectorLayer EditLayer(string path, ShapefileOptions options = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| オプション | ShapefileOptions | ドライバー固有のオプション。 |

### 戻り値

[`VectorLayer`](../../../aspose.gis/vectorlayer/) のインスタンスです。

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, ShapefileOptions) {#editlayer_1}

レイヤーを編集用に開きます。

```csharp
public VectorLayer EditLayer(AbstractPath path, ShapefileOptions options = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| オプション | ShapefileOptions | ドライバー固有のオプション。 |

### 戻り値

[`VectorLayer`](../../../aspose.gis/vectorlayer/) のインスタンスです。

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)


