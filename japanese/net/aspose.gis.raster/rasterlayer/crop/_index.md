---
title: "RasterLayer.Crop"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "RasterLayer メソッド。シェイプ形状とバンドマスクを使用してラスタレイヤーを切り取ります。"
type: docs
weight: 110
url: /ja/net/aspose.gis.raster/rasterlayer/crop/
---
## Crop(IGeometry, double[]) {#crop}

シェイプ フォーム（およびバンド マスク）を使用してラスタ レイヤーをクロップします。

```csharp
public RasterLayer Crop(IGeometry geometry, double[] masks = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| ジオメトリ | IGeometry | ジオメトリはシェイプ形状を表します。 |
| マスク | Double[] | 切り取りレイヤー用マスク |

### 戻り値

切り取られたラスタ層です。交差が見つからない場合は `null` を返します。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は null にできません。パラメーター名: geometry。 |
| NotSupportedException | 引数はポリゴンまたはサーフェス以外にできません。パラメーター名: geometry。 |
| InvalidOperationException | 元のレイヤーは別の CropRasterLayer にできません。 |
| [GisException](../../../aspose.gis/gisexception/) | レイヤーの切り取り中にエラーが発生しました。 |

### 関連項目

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)

---

## Crop(double[]) {#crop_1}

バンド マスクを使用してラスタ レイヤーをクロップします)。

```csharp
public RasterLayer Crop(double[] masks)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| マスク | Double[] | 切り取りレイヤー用マスク |

### 戻り値

切り取られたラスタ層です。交差が見つからない場合は `null` を返します。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException |  |

### 関連項目

* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


