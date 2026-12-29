---
title: "Geometry.Relate"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。 このジオメトリと指定されたジオメトリの DE9IM 交差行列が提供されたパターンと一致するかどうかを判定します"
type: docs
weight: 300
url: /ja/net/aspose.gis.geometries/geometry/relate/
---
## Geometry.Relate method

このジオメトリと指定されたジオメトリの DE-9IM 交差行列が提供されたパターンと一致するかどうかを判定します。

```csharp
public bool Relate(IGeometry other, string intersectionPatternMatrix)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | ジオメトリです。 |
| intersectionPatternMatrix | String | マッチさせるパターンです。長さが 9 の文字列である必要があります。文字列の各文字は交差の期待次元を表します: 文字 0 - ジオメトリの内部同士の間。文字 1 - このジオメトリの内部と他のジオメトリの境界の間。文字 2 - このジオメトリの内部と他のジオメトリの外部の間。文字 3 - このジオメトリの境界と他のジオメトリの内部の間。文字 4 - ジオメトリの境界同士の間。文字 5 - このジオメトリの境界と他のジオメトリの外部の間。文字 6 - このジオメトリの外部と他のジオメトリの内部の間。文字 7 - このジオメトリの外部と他のジオメトリの境界の間。文字 8 - ジオメトリの外部同士の間。各文字の可能な値は: * - 任意の値;F - 交差なし;T - 任意の交差;0 - 点の交差（例: 共有点）;1 - 線の交差（例: 共有線分）;2 - 面の交差（例: 共有ポリゴン部分）; 例えば、交差パターン "F0*******" は、ジオメトリの内部間に交差がなく、境界間の交差は点である必要があることを意味します。 |

### 戻り値

`true` この交差行列がパターンに一致する場合; `false` それ以外の場合。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | *other* は `null` です。 |
| ArgumentException | ジオメトリの一つが無効であるため、操作を完了できません。 |
| ArgumentException | ジオメトリの [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) が等価ではありません。同じ空間参照系にジオメトリを変換するには、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

## 備考

このメソッドは DE-9IM 交差行列を構築し、パターンと照合します。DE-9IM 交差行列の詳細については OpenGIS Simple Features Specification を参照してください。

## 例

以下のコード:

```csharp
geometry.Relate(other, "T*F**FFF*");
```

ジオメトリが空間的に等しいかどうかを検出します。

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


