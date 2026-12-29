---
title: "IGeometry.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IGeometry メソッド。 デフォルトの許容誤差を使用して、このジオメトリの近似または同等の非曲線バージョンを取得します。"
type: docs
weight: 350
url: /ja/net/aspose.gis.geometries/igeometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

デフォルトの `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。

```csharp
public IGeometry ToLinearGeometry()
```

### 戻り値

曲線ジオメトリを持たないジオメトリ。これはデフォルトの `tolerance` を使用した `ToLinearGeometry` と同等です。デフォルトの `tolerance` はこのジオメトリの [`SpatialReferenceSystem`](../spatialreferencesystem/) によって定義されます： 投影 SRS の場合、許容誤差は 0.001 メートル（SRS の単位）です。 地理的 SRS の場合、許容誤差は `1e-5` 度（SRS の単位）です。 不明な SRS の場合、許容誤差は `1e-5` です。適用される変換の詳細については `ToLinearGeometry` 仕様を参照してください。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | このジオメトリは無効であるため、操作を完了できません。 |

### 関連項目

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

指定された `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 許容誤差 | Double | 使用する `tolerance`。結果は曲線ジオメトリから `tolerance` 未満の距離になることが保証されます。ただし、ジオメトリを直線化するために必要な点数が現在 10000 点に設定されている四半円ごとの最大数を超える場合は除きます。 |

### 戻り値

曲線ジオメトリを持たないジオメトリ。以下の変換が適用されます：CircularStrings は線形化され（指定された *tolerance* で LineString に変換）、CompoundCurves は `LineString` に結合され、CurvePolygons は Polygon に変換され、MultiCurves は MultiLineString に変換され、MultiSurfaces は MultiPolygon に変換されます。その結果、出力ジオメトリの [`HasCurveGeometry`](../hascurvegeometry/) は `false` になります。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` が `0` 以下です。 |
| InvalidOperationException | このジオメトリは無効であるため、操作を完了できません。 |

### 関連項目

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


