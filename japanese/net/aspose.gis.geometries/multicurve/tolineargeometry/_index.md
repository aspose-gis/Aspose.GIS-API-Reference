---
title: "MultiCurve.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "MultiCurve メソッド。指定された許容誤差を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します"
type: docs
weight: 70
url: /ja/net/aspose.gis.geometries/multicurve/tolineargeometry/
---
## ToLinearGeometry(double) {#tolineargeometry_5}

指定された `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 許容誤差 | Double | `tolerance` の使用方法。結果は曲線ジオメトリから `tolerance` 未満の距離になることが保証されます。ただし、ジオメトリを直線化するために必要な点数が現在 10000 点に設定されている四半円ごとの最大数を超える場合は除きます。 |

### 戻り値

この [`IMultiLineString`](../../imultilinestring/) はこの [`IMultiCurve`](../../imulticurve/) に近似または等価です：このオブジェクトが [`IMultiLineString`](../../imultilinestring/) 自身である場合、結果はこのオブジェクトと等価です。オブジェクトが [`IMultiLineString`](../../imultilinestring/) でない場合、すべての曲線が直線化され、新しい `IMultiLineString` が作成されます

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` が `0` 以下です。 |
| InvalidOperationException | このジオメトリは無効であるため、操作を完了できません。 |

### 関連項目

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry() {#tolineargeometry_4}

デフォルトの `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。

```csharp
public IMultiLineString ToLinearGeometry()
```

### 戻り値

この [`IMultiCurve`](../../imulticurve/) に近似または等価な [`IMultiLineString`](../../imultilinestring/) です。これはデフォルトの `tolerance` を使用した [`ToLinearGeometry`](../../imulticurve/tolineargeometry/) の等価です。デフォルト `tolerance` の値はこのジオメトリの [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) に依存します：投影 SRS の場合、許容誤差は 0.001 メートル（SRS の単位）です。測地 SRS の場合、許容誤差は `1e-5` 度（SRS の単位）です。未知の SRS の場合、許容誤差は `1e-5` です。適用される変換の詳細については、[`ToLinearGeometry`](../../imulticurve/tolineargeometry/) の仕様を参照してください。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | このジオメトリは無効であるため、操作を完了できません。 |

### 関連項目

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)


