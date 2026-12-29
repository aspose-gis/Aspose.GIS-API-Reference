---
title: "IGeometry.Within"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IGeometry メソッド。このジオメトリが指定された範囲内にあるかどうかを判定します"
type: docs
weight: 380
url: /ja/net/aspose.gis.geometries/igeometry/within/
---
## Within(Extent) {#within}

このジオメトリが指定された範囲内にあるかどうかを判定します。

```csharp
public bool Within(Extent extent)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 範囲 | 範囲 | その範囲です。 |

### 戻り値

`true` このジオメトリが範囲内にある場合; `false` それ以外の場合。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |

### 関連項目

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

このジオメトリが指定されたジオメトリ内にあるかどうかを判定します。

```csharp
public bool Within(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | ジオメトリです。 |

### 戻り値

`true` このジオメトリが別のジオメトリに「空間的に含まれる」場合。`false` それ以外の場合。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | ジオメトリの一つが無効であるため、操作を完了できません。 |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) のジオメトリは等価ではありません。同じ空間参照系にジオメトリを変換するために、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

## 備考

このメソッドは、DE-9IM 交差行列に基づいて、あるジオメトリが別のジオメトリの内部にあるかどうかをテストします。あるジオメトリが別のジオメトリの内部にあるとは、別のジオメトリがそのジオメトリのすべての点を含み、ジオメトリの内部が交差している場合です。このメソッドは次と同等です:

```csharp
this.Relate(other, "T*F**F***");
```

DE-9IM と「空間的に含まれる」関係の詳細については、OpenGIS Simple Features Specification を参照してください。

### 関連項目

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


