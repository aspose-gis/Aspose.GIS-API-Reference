---
title: "MultiSurface.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "MultiSurface メソッド。 デフォルトの許容誤差を使用して、このジオメトリの近似または同等の非曲線バージョンを取得します"
type: docs
weight: 60
url: /ja/net/aspose.gis.geometries/multisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_4}

デフォルトの `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。

```csharp
public IMultiPolygon ToLinearGeometry()
```

### 戻り値

この [`IMultiSurface`](../../imultisurface/) に近似または同等の [`IMultiPolygon`](../../imultipolygon/) です。 これはデフォルト `tolerance` を使用した [`ToLinearGeometry`](../../imultisurface/tolineargeometry/) と同等です。 デフォルト `tolerance` の値はこのジオメトリの [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) に依存します：  投影 SRS の場合、許容誤差は 0.001 メートル（SRS の単位）です。  地理的 SRS の場合、許容誤差は `1e-5` 度（SRS の単位）です。  不明な SRS の場合、許容誤差は `1e-5` です。  適用される変換の詳細については、[`ToLinearGeometry`](../../imultisurface/tolineargeometry/) の仕様を参照してください。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | このジオメトリは無効であるため、操作を完了できません。 |

### 関連項目

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_5}

指定された `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 許容誤差 | Double | `tolerance` の使用方法。結果は曲線ジオメトリから `tolerance` 未満の距離になることが保証されます。ただし、ジオメトリを直線化するために必要な点数が現在 10000 点に設定されている四半円ごとの最大数を超える場合は除きます。 |

### 戻り値

この [`IMultiSurface`](../../imultisurface/) に近似または同等の [`IMultiPolygon`](../../imultipolygon/) です： このオブジェクトが [`IMultiPolygon`](../../imultipolygon/) 自身である場合、結果はこのオブジェクトと同等です。 オブジェクトが [`IMultiPolygon`](../../imultipolygon/) でない場合、すべてのサーフェスが線形化され、新しい `IMultiPolygon` が作成されます。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` が `0` 以下です。 |
| InvalidOperationException | このジオメトリは無効であるため、操作を完了できません。 |

### 関連項目

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)


