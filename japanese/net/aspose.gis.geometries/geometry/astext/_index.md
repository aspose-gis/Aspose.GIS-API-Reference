---
title: "Geometry.AsText"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。このジオメトリを WellKnown Text 表現に変換します"
type: docs
weight: 130
url: /ja/net/aspose.gis.geometries/geometry/astext/
---
## AsText() {#astext}

このジオメトリを Well-Known Text 表現に変換します。

```csharp
public string AsText()
```

### 戻り値

このジオメトリの Well-Known Text 表現です。

## 備考

このメソッドの出力は Iso WKT バリアントです。デフォルトの数値形式は [`General`](../../../aspose.gis/numericformat/general/)（\"0\"精度）です。

### 関連項目

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

このジオメトリを Well-Known Text 表現に変換します。

```csharp
public string AsText(WktVariant variant)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| バリアント | WktVariant | 使用する Well-Known Text バリアントです。 |

### 戻り値

このジオメトリの Well-Known Text 表現です。

### 例外

| 例外 | 条件 |
| --- | --- |
| NotSupportedException | ジオメトリは要求された WKT バリアントで表現できません。現在、これはジオメトリの [`HasCurveGeometry`](../hascurvegeometry/) が `true` で、WKT バリアントが SimpleFeatureAccessOutdated の場合に発生します。 |
| ArgumentOutOfRangeException | *variant* は有効な [`WktVariant`](../../wktvariant/) ではありません。 |

## 備考

デフォルトの数値形式は [`General`](../../../aspose.gis/numericformat/general/)（\"0\"精度）です。

### 関連項目

* enum [WktVariant](../../wktvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

このジオメトリを Well-Known Text 表現に変換します。

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| バリアント | WktVariant | 使用する Well-Known Text バリアントです。 |
| format | NumericFormat | 文字列への変換用座標形式です。取得するには [`NumericFormat`](../../../aspose.gis/numericformat/) を参照してください。 |

### 戻り値

このジオメトリの Well-Known Text 表現です。

### 例外

| 例外 | 条件 |
| --- | --- |
| NotSupportedException | ジオメトリは要求された WKT バリアントで表現できません。現在、これはジオメトリの [`HasCurveGeometry`](../hascurvegeometry/) が `true` で、WKT バリアントが SimpleFeatureAccessOutdated の場合に発生します。 |
| ArgumentOutOfRangeException | *variant* は有効な [`WktVariant`](../../wktvariant/) ではありません。 |

### 関連項目

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


