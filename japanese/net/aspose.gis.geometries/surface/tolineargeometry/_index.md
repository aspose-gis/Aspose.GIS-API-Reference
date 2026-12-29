---
title: "Surface.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Surface メソッド。デフォルトの許容誤差を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。"
type: docs
weight: 40
url: /ja/net/aspose.gis.geometries/surface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

デフォルトの `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。

```csharp
public IPolygon ToLinearGeometry()
```

### 戻り値

この `ISurface` に近似または等価な [`IPolygon`](../../ipolygon/) です。これはデフォルトの `tolerance` を使用した [`ToLinearGeometry`](../../isurface/tolineargeometry/) と同等です。デフォルトの `tolerance` の値はこのジオメトリの [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) に依存します：  投影 SRS の場合、許容誤差は 0.001 メートル（SRS の単位）です  地理的 SRS の場合、許容誤差は `1e-5` 度（SRS の単位）です  不明な SRS の場合、許容誤差は `1e-5` です  適用される変換の詳細については、[`ToLinearGeometry`](../../isurface/tolineargeometry/) の仕様を参照してください。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | このジオメトリは無効であるため、操作を完了できません。 |

### 関連項目

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

指定された `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。

```csharp
public IPolygon ToLinearGeometry(double tolerance)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 許容誤差 | Double | `tolerance` の使用方法。結果は曲線ジオメトリから `tolerance` 未満の距離になることが保証されます。ただし、ジオメトリを直線化するために必要な点数が現在 10000 点に設定されている四半円ごとの最大数を超える場合は除きます。 |

### 戻り値

この `ISurface` に近似または等価な [`IPolygon`](../../ipolygon/)：  このオブジェクトが [`IPolygon`](../../ipolygon/) 自身である場合、結果はこのオブジェクトと等価です。  このオブジェクトが [`IPolygon`](../../ipolygon/) でない場合、直線化されて [`IPolygon`](../../ipolygon/) が作成されます。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` が `0` 以下です。 |
| InvalidOperationException | このジオメトリは無効であるため、操作を完了できません。 |

### 関連項目

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)


