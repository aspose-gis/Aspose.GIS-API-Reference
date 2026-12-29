---
title: "Geometry.SpatiallyEquals"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。このジオメトリが指定されたジオメトリと空間的に等しいかどうかを判定します"
type: docs
weight: 370
url: /ja/net/aspose.gis.geometries/geometry/spatiallyequals/
---
## Geometry.SpatiallyEquals method

このジオメトリが指定されたジオメトリと空間的に等しいかどうかを判定します。

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | ジオメトリです。 |

### 戻り値

`true` このジオメトリが指定されたジオメトリと "空間的に等しい" 場合。 `false` それ以外の場合。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | ジオメトリの一つが無効であるため、操作を完了できません。 |
| ArgumentException | ジオメトリの [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) が等価ではありません。同じ空間参照系にジオメトリを変換するには、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

## 備考

このメソッドは DE-9IM 交差行列に基づく等価性をテストします。コンポーネントの順序（例: ポリゴンの内部リングの順序）や Z および M の値には依存しません。基本的に、2 次元空間に投影したときに 2 つのジオメトリが同じ "空間" を占めているかをテストします。このメソッドは次と同等です:

```csharp
this.Relate(other, "T*F**FFF*");
```

DE-9IM の詳細については OpenGIS Simple Features Specification を参照してください。

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


