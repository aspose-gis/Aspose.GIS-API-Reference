---
title: "RasterLayer.GetSpatialPoint"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "RasterLayer メソッド。指定された列と行を空間座標に変換します。"
type: docs
weight: 150
url: /ja/net/aspose.gis.raster/rasterlayer/getspatialpoint/
---
## RasterLayer.GetSpatialPoint method

指定された列と行を空間座標に変換します。

```csharp
public IPoint GetSpatialPoint(int cellX, int cellY)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| cellX | Int32 | 列（x座標）の値です。番号は0から始まります。 |
| cellY | Int32 | 行（y座標）の値です。番号は0から始まります。 |

### 戻り値

列と行が与えられたとき、左上隅の x 座標を返します。

## 備考

いずれかのパラメータがラスタの対応する次元の範囲外で渡された場合、ラスタの境界外でもグリッドが適用可能であると仮定して、ラスタ外の座標を返します。

### 関連項目

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


