---
title: "Geometry.AsBinary"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。このジオメトリを WellKnown Binary 表現に変換します。"
type: docs
weight: 110
url: /ja/net/aspose.gis.geometries/geometry/asbinary/
---
## AsBinary() {#asbinary}

このジオメトリを Well-Known Binary 表現に変換します。

```csharp
public byte[] AsBinary()
```

### 戻り値

このジオメトリの Well-Known Binary 表現です。

## 備考

このメソッドの出力は Iso WKB バリアントです。

### 関連項目

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

このジオメトリを Well-Known Binary 表現に変換します。

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| バリアント | WkbVariant | 使用する Well-Known Binary バリアントです。 |

### 戻り値

このジオメトリの Well-Known Binary 表現です。

### 例外

| 例外 | 条件 |
| --- | --- |
| NotSupportedException | Geometry は要求された WKB バリアントで表現できません。現在、これはジオメトリの [`HasCurveGeometry`](../hascurvegeometry/) が `true` で、WKB バリアントが SimpleFeatureAccessOutdated の場合に発生します。 |
| ArgumentOutOfRangeException | *variant* は有効な [`WkbVariant`](../../wkbvariant/) ではありません。 |

### 関連項目

* enum [WkbVariant](../../wkbvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


