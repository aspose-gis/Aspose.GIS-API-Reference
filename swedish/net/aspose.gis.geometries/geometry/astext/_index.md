---
title: "Geometry.AsText"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry-metod. Översätter denna geometri till dess WellKnown Text-representation"
type: docs
weight: 130
url: /sv/net/aspose.gis.geometries/geometry/astext/
---
## AsText() {#astext}

Översätter denna geometri till dess Well-Known Text-representation.

```csharp
public string AsText()
```

### Returvärde

Well-Known Text-representation av denna geometri.

## Anmärkningar

Utdata från denna metod är i Iso WKT-variant. Standard numeriskt format är [`General`](../../../aspose.gis/numericformat/general/) (med "0" precision).

### Se även

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

Översätter denna geometri till dess Well-Known Text-representation.

```csharp
public string AsText(WktVariant variant)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| variant | WktVariant | Well-Known Text-variant att använda. |

### Returvärde

Well-Known Text-representation av denna geometri.

### Undantag

| undantag | villkor |
| --- | --- |
| NotSupportedException | Geometri kan inte representeras i den begärda WKT-varianten. Detta inträffar för närvarande när [`HasCurveGeometry`](../hascurvegeometry/) för geometrin är `true` och WKT-varianten är SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* är inte en giltig [`WktVariant`](../../wktvariant/). |

## Anmärkningar

Standard numeriskt format är [`General`](../../../aspose.gis/numericformat/general/) (med "0" precision).

### Se även

* enum [WktVariant](../../wktvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

Översätter denna geometri till dess Well-Known Text-representation.

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| variant | WktVariant | Well-Known Text-variant att använda. |
| format | NumericFormat | Koordinatformat för konvertering till sträng. Se [`NumericFormat`](../../../aspose.gis/numericformat/) för att få det. |

### Returvärde

Well-Known Text-representation av denna geometri.

### Undantag

| undantag | villkor |
| --- | --- |
| NotSupportedException | Geometri kan inte representeras i den begärda WKT-varianten. Detta inträffar för närvarande när [`HasCurveGeometry`](../hascurvegeometry/) för geometrin är `true` och WKT-varianten är SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* är inte en giltig [`WktVariant`](../../wktvariant/). |

### Se även

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


