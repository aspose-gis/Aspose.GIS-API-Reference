---
title: "Curve.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Curve メソッド。デフォルトの許容誤差を使用して、このジオメトリの近似または同等の非曲線バージョンを取得します"
type: docs
weight: 70
url: /ja/net/aspose.gis.geometries/curve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

デフォルトの `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。

```csharp
public ILineString ToLinearGeometry()
```

### 戻り値

この曲線に近似または等価な[`ILineString`](../../ilinestring/)です。これはデフォルトの `tolerance` を使用した[`ToLinearGeometry`](../../icurve/tolineargeometry/)と同等です。デフォルト `tolerance` の値はこのジオメトリの[`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)に依存します： 投影 SRS の場合、許容誤差は 0.001 メートル（SRS の単位）です。 地理的 SRS の場合、許容誤差は `1e-5` 度（SRS の単位）です。 不明な SRS の場合、許容誤差は `1e-5` です。 どの変換が適用されるかの詳細については、[`ToLinearGeometry`](../../icurve/tolineargeometry/) の仕様を参照してください。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | このジオメトリは無効であるため、操作を完了できません。 |

### 関連項目

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

指定された `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。

```csharp
public ILineString ToLinearGeometry(double tolerance)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 許容誤差 | Double | `tolerance` の使用方法。結果は曲線ジオメトリから `tolerance` 未満の距離になることが保証されます。ただし、ジオメトリを直線化するために必要な点数が現在 10000 点に設定されている四半円ごとの最大数を超える場合は除きます。 |

### 戻り値

この曲線に近似または等価な[`ILineString`](../../ilinestring/)です： このオブジェクトが[`ILineString`](../../ilinestring/)そのものの場合、結果はこのオブジェクトと等価です。 このオブジェクトが[`ICircularString`](../../icircularstring/)の場合、結果は指定された *tolerance* で線形化された円弧文字列です。 このオブジェクトが[`ICompoundCurve`](../../icompoundcurve/)の場合、すべての曲線が線形化され、[`ILineString`](../../ilinestring/)に結合されます。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` が `0` 以下です。 |
| InvalidOperationException | このジオメトリは無効であるため、操作を完了できません。 |

### 関連項目

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)


