---
title: "Extent.Intersects"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Extent メソッド。この範囲が引数と交差するかどうかを判定します"
type: docs
weight: 190
url: /ja/net/aspose.gis/extent/intersects/
---
## Intersects(Extent) {#intersects}

この範囲が引数と交差するかどうかを判断します。

```csharp
public bool Intersects(Extent extent)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 範囲 | 範囲 | 別の範囲。 |

### 戻り値

この範囲が引数と交差するかどうかを示す値。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | この範囲と引数の [`SpatialReferenceSystem`](../spatialreferencesystem/) は両方とも `null` ではなく、互いに等しくありません。 |

### 関連項目

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

この範囲が引数と交差するかどうかを判断します。

```csharp
public bool Intersects(IGeometry geometry)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| ジオメトリ | IGeometry | 交差をテストするジオメトリ |

### 戻り値

この範囲が引数と交差するかどうかを示す値。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | この範囲と引数の [`SpatialReferenceSystem`](../spatialreferencesystem/) は両方とも `null` ではなく、互いに等しくありません。 |

### 関連項目

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


