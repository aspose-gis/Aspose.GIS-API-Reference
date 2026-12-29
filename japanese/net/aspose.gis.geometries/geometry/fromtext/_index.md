---
title: "Geometry.FromText"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。その WellKnown Text 表現からジオメトリを作成します。"
type: docs
weight: 480
url: /ja/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

Well-Known Text 表現からジオメトリを作成します。

```csharp
public static IGeometry FromText(string wkt)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| wkt | String | ジオメトリの Well-Known Text 表現。 |

### 戻り値

引数で表現されたジオメトリ。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数が null です。 |
| NotSupportedException | 引数はサポートされていないタイプのジオメトリを表します。 |
| FormatException | 引数は有効な Well-Known Text ではありません。 |

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

Well-Known Text 表現からジオメトリを作成します。

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| wkt | String | ジオメトリの Well-Known Text 表現。 |
| spatialReferenceSystem | SpatialReferenceSystem | ジオメトリに割り当てられる空間参照系。 |

### 戻り値

引数で表現されたジオメトリ。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数が null です。 |
| NotSupportedException | 引数はサポートされていないタイプのジオメトリを表します。 |
| FormatException | 引数は有効な Well-Known Text ではありません。 |

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


