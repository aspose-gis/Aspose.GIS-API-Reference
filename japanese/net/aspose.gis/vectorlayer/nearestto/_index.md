---
title: "VectorLayer.NearestTo"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorLayer メソッド。指定された座標に最も近いフィーチャを取得します"
type: docs
weight: 170
url: /ja/net/aspose.gis/vectorlayer/nearestto/
---
## NearestTo(double, double) {#nearestto_1}

提供された座標に最も近いフィーチャを取得します。

```csharp
public Feature NearestTo(double x, double y)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| x | Double | 座標の X。 |
| y | Double | 座標の Y。 |

### 戻り値

指定された座標に最も近いフィーチャ。

### 関連項目

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## NearestTo(IPoint) {#nearestto}

提供された点に最も近いフィーチャを取得します。

```csharp
public Feature NearestTo(IPoint point)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| ポイント | IPoint | 点。 |

### 戻り値

指定された点に最も近いフィーチャ。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 点が `null` です。 |
| ArgumentException | 点が空または無効です。 |

### 関連項目

* class [Feature](../../feature/)
* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


