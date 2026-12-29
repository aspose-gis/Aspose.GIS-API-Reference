---
title: "IGeometry.AsText"
second_title: "Aspose.GIS for .NET API 参考"
description: "IGeometry 方法。将此几何体转换为其 WellKnown Text 表示"
type: docs
weight: 120
url: /zh/net/aspose.gis.geometries/igeometry/astext/
---
## AsText() {#astext}

将此几何体转换为其 Well-Known Text 表示形式。

```csharp
public string AsText()
```

### 返回值

此几何体的 Well-Known Text 表示。

## 备注

此方法的输出采用 Iso WKT 变体。

### 另见

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

将此几何体转换为其 Well-Known Text 表示形式。

```csharp
public string AsText(WktVariant variant)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 变体 | WktVariant | 要使用的 Well-Known Text 变体。 |

### 返回值

此几何体的 Well-Known Text 表示。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotSupportedException | 请求的 WKT 变体不支持该几何体。以下几何体仅在 Iso WKT 变体中受支持：[`CircularString`](../../circularstring/)[`CompoundCurve`](../../compoundcurve/)[`CurvePolygon`](../../curvepolygon/)[`MultiCurve`](../../multicurve/)[`MultiSurface`](../../multisurface/) 其他所有几何体均支持任意 WKT 变体。 |
| ArgumentOutOfRangeException | *variant* 不是有效的[`WktVariant`](../../wktvariant/)。 |

### 另见

* enum [WktVariant](../../wktvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

将此几何体转换为其 Well-Known Text 表示形式。

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 变体 | WktVariant | 要使用的 Well-Known Text 变体。 |
| format | NumericFormat | 坐标格式用于转换为字符串。请参阅 [`NumericFormat`](../../../aspose.gis/numericformat/) 获取它。 |

### 返回值

此几何体的 Well-Known Text 表示。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotSupportedException | Geometry 无法以请求的 WKT 变体表示。当几何体的[`HasCurveGeometry`](../hascurvegeometry/)为 `true` 且 WKT 变体为 SimpleFeatureAccessOutdated 时会出现此情况。 |
| ArgumentOutOfRangeException | *variant* 不是有效的[`WktVariant`](../../wktvariant/)。 |

### 另见

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


