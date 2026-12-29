---
title: "GeometryCollection.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GeometryCollection メソッド。デフォルトの許容誤差を使用して、このジオメトリの近似または同等の非曲線バージョンを取得します"
type: docs
weight: 220
url: /ja/net/aspose.gis.geometries/geometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

デフォルトの `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。

```csharp
public IGeometryCollection ToLinearGeometry()
```

### 戻り値

曲線ジオメトリを持たないジオメトリ。このジオメトリは、デフォルトの `tolerance` を使用した [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) と同等です。デフォルト `tolerance` の値は、このジオメトリの [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) に依存します： 投影 SRS の場合、許容誤差は 0.001 メートル（SRS の単位）です。 地理的 SRS の場合、許容誤差は `1e-5` 度（SRS の単位）です。 不明な SRS の場合、許容誤差は `1e-5` です。 どの変換が適用されるかの詳細については、[`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) の仕様を参照してください。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | このジオメトリは無効であるため、操作を完了できません。 |

### 関連項目

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

指定された `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 許容誤差 | Double | 使用する `tolerance`。結果は曲線ジオメトリから `tolerance` 未満の距離になることが保証されます。 |

### 戻り値

曲線ジオメトリを持たないジオメトリ。以下の変換が適用されます：CircularStrings は線形化され（指定された *tolerance* で LineString に変換）、CompoundCurves は `LineString` に結合され、CurvePolygons は Polygon に変換され、MultiCurves は MultiCurves に変換され、MultiSurfaces は MultiPolygons に変換されます。その結果、出力ジオメトリの [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) は `false` です。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` が `0` 以下です。 |
| InvalidOperationException | このジオメトリは無効であるため、操作を完了できません。 |

### 関連項目

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


