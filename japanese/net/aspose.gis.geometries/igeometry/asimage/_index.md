---
title: "IGeometry.AsImage"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IGeometry method. このジオメトリを画像表現にエクスポートします"
type: docs
weight: 110
url: /ja/net/aspose.gis.geometries/igeometry/asimage/
---
## AsImage(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_1}

このジオメトリを画像表現にエクスポートします。

```csharp
public void AsImage(AbstractPath outputPath, Measurement width, Measurement height, 
    Renderer renderer, VectorSymbolizer symbolizer = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| outputPath | AbstractPath | 出力画像へのパスです。 |
| width | 測定 | マップの幅。 |
| height | 測定 | マップの高さ。 |
| renderer | Renderer | 使用する Renderer。 |
| symbolizer | VectorSymbolizer | レンダリングに使用するシンボライザです。`null` の場合、デフォルトのシンボライザが使用されます。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 任意の引数 `null`。 |
| IOException | I/O エラーが発生しました。 |
| [GisException](../../../aspose.gis/gisexception/) | GIS データの処理または読み取り中にエラーが発生しました。 |
| ArgumentException | 幅または高さの単位は !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | 幅または高さが負またはゼロです。 |

### 関連項目

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(string, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_2}

このジオメトリを画像表現にエクスポートします。

```csharp
public void AsImage(string outputPath, Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| outputPath | String | 出力画像へのパスです。 |
| width | 測定 | マップの幅。 |
| height | 測定 | マップの高さ。 |
| renderer | Renderer | 使用する Renderer。 |
| symbolizer | VectorSymbolizer | レンダリングに使用するシンボライザです。`null` の場合、デフォルトのシンボライザが使用されます。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 任意の引数 `null`。 |
| IOException | I/O エラーが発生しました。 |
| [GisException](../../../aspose.gis/gisexception/) | GIS データの処理または読み取り中にエラーが発生しました。 |
| ArgumentException | 幅または高さの単位は !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | 幅または高さが負またはゼロです。 |

### 関連項目

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage}

このジオメトリを画像表現にエクスポートします。

```csharp
public Stream AsImage(Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| width | 測定 | マップの幅。 |
| height | 測定 | マップの高さ。 |
| renderer | Renderer | 使用する Renderer。 |
| symbolizer | VectorSymbolizer | レンダリングに使用するシンボライザです。`null` の場合、デフォルトのシンボライザが使用されます。 |

### 戻り値

ストリームとしての画像

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 任意の引数 `null`。 |
| IOException | I/O エラーが発生しました。 |
| [GisException](../../../aspose.gis/gisexception/) | GIS データの処理または読み取り中にエラーが発生しました。 |
| ArgumentException | 幅または高さの単位は !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | 幅または高さが負またはゼロです。 |

### 関連項目

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


