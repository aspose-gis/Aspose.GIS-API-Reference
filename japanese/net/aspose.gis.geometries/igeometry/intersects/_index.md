---
title: "IGeometry.Intersects"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IGeometry method. このジオメトリが指定された範囲と交差するかどうかを判定します"
type: docs
weight: 270
url: /ja/net/aspose.gis.geometries/igeometry/intersects/
---
## Intersects(Extent) {#intersects}

このジオメトリが指定された範囲と交差するかどうかを判定します。

```csharp
public bool Intersects(Extent extent)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 範囲 | 範囲 | その範囲です。 |

### 戻り値

`true` このジオメトリが範囲と交差する場合; `false` それ以外の場合。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |

### 関連項目

* method [Intersects](../../../aspose.gis/extent/intersects/)
* class [Extent](../../../aspose.gis/extent/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

このジオメトリと指定されたジオメトリが交差するかどうかを判定します。

```csharp
public bool Intersects(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | ジオメトリです。 |

### 戻り値

`true` このジオメトリが別のジオメトリと "spatially intersects" する場合。 `false` それ以外の場合。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | ジオメトリの一つが無効であるため、操作を完了できません。 |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) のジオメトリは等価ではありません。同じ空間参照系にジオメトリを変換するために、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

## 備考

このメソッドは次と同等です:

```csharp
!this.Disjoint(other);
```

これは [`Disjoint`](../disjoint/) の否定です。詳細については [`Disjoint`](../disjoint/) を参照してください。

### 関連項目

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


