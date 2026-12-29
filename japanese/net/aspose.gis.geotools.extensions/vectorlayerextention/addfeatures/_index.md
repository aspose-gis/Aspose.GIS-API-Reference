---
title: "VectorLayerExtention.AddFeatures"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorLayerExtention メソッド。ジェネリックリストを使用してフィーチャーを追加"
type: docs
weight: 10
url: /ja/net/aspose.gis.geotools.extensions/vectorlayerextention/addfeatures/
---
## AddFeatures&lt;T&gt;(this VectorLayer, List&lt;T&gt;) {#addfeatures_1}

汎用リストを使用してフィーチャを追加します。

```csharp
public static void AddFeatures<T>(this VectorLayer layer, List<T> featuresData)
    where T : new()
```

| パラメーター | 説明 |
| --- | --- |
| T | 汎用型。 |
| レイヤー | 追加するレイヤー。 |
| featuresData | 入力データ。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)

---

## AddFeatures(this VectorLayer, IEnumerable&lt;IGeometry&gt;) {#addfeatures}

汎用リストを使用してフィーチャを追加します。

```csharp
public static void AddFeatures(this VectorLayer layer, IEnumerable<IGeometry> geometries)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| レイヤー | VectorLayer | 追加するレイヤー。 |
| ジオメトリ | IEnumerable`1 | 入力ジオメトリ。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)


