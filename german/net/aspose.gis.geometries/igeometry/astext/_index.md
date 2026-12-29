---
title: "IGeometry.AsText"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry Methode. Übersetzt diese Geometrie in ihre WellKnown Text-Darstellung"
type: docs
weight: 120
url: /de/net/aspose.gis.geometries/igeometry/astext/
---
## AsText() {#astext}

Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung.

```csharp
public string AsText()
```

### Rückgabewert

Well-Known Text-Darstellung dieser Geometrie.

## Bemerkungen

Die Ausgabe dieser Methode ist in der Iso-WKT-Variante.

### Siehe auch

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung.

```csharp
public string AsText(WktVariant variant)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Variante | WktVariant | Zu verwendende Well-Known Text-Variante. |

### Rückgabewert

Well-Known Text-Darstellung dieser Geometrie.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| NotSupportedException | Die Geometrie wird von der angeforderten WKT-Variante nicht unterstützt. Die folgenden Geometrien werden nur von der Iso-WKT-Variante unterstützt: [`CircularString`](../../circularstring/)[`CompoundCurve`](../../compoundcurve/)[`CurvePolygon`](../../curvepolygon/)[`MultiCurve`](../../multicurve/)[`MultiSurface`](../../multisurface/) Alle anderen Geometrien werden von jeder WKT-Variante unterstützt. |
| ArgumentOutOfRangeException | *variant* ist kein gültiges [`WktVariant`](../../wktvariant/). |

### Siehe auch

* enum [WktVariant](../../wktvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung.

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Variante | WktVariant | Zu verwendende Well-Known Text-Variante. |
| format | NumericFormat | Koordinatenformat für die Umwandlung in einen String. Siehe [`NumericFormat`](../../../aspose.gis/numericformat/) für weitere Informationen. |

### Rückgabewert

Well-Known Text-Darstellung dieser Geometrie.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| NotSupportedException | Geometry kann nicht in der angeforderten WKT-Variante dargestellt werden. Derzeit tritt dies auf, wenn [`HasCurveGeometry`](../hascurvegeometry/) der Geometrie `true` ist und die WKT-Variante SimpleFeatureAccessOutdated ist. |
| ArgumentOutOfRangeException | *variant* ist kein gültiges [`WktVariant`](../../wktvariant/). |

### Siehe auch

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


