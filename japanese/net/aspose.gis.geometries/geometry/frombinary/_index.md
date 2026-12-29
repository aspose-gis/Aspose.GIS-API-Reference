---
title: "Geometry.FromBinary"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。 WellKnown Binary 表現からジオメトリを作成します"
type: docs
weight: 470
url: /ja/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

Well-Known Binary 表現からジオメトリを作成します。

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| wkb | Byte[] | ジオメトリの Well-Known Binary 表現です。 |

### 戻り値

引数で表現されたジオメトリ。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数が null です。 |
| NotSupportedException | 引数はサポートされていないタイプのジオメトリを表します。 |
| FormatException | 引数は有効な Well-Known Binary ではありません。 |

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

Well-Known Binary 表現からジオメトリを作成します。

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| wkb | Byte[] | ジオメトリの Well-Known Binary 表現です。 |
| spatialReferenceSystem | SpatialReferenceSystem | ジオメトリに割り当てられる空間参照系。 |

### 戻り値

引数で表現されたジオメトリ。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数が null です。 |
| NotSupportedException | 引数はサポートされていないタイプのジオメトリを表します。 |
| FormatException | 引数は有効な Well-Known Binary ではありません。 |

## 備考

ジオメトリの後に余分なバイトがある場合、FormatException 例外がスローされます。

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


