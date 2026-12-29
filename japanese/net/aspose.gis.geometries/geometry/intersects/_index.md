---
title: "Geometry.Intersects"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。このジオメトリが指定された範囲と交差するかどうかを判定します。"
type: docs
weight: 280
url: /ja/net/aspose.gis.geometries/geometry/intersects/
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
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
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
| ArgumentException | ジオメトリの [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) が等価ではありません。同じ空間参照系にジオメトリを変換するには、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

## 備考

このメソッドは次と同等です:

```csharp
!this.Disjoint(other);
```

これは [`Disjoint`](../../igeometry/disjoint/) の否定です。詳細については [`Disjoint`](../../igeometry/disjoint/) を参照してください。

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


