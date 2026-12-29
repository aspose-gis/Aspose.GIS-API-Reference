---
title: "Geometry.AsText"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry-Methode. Übersetzt diese Geometrie in ihre WellKnown Text-Darstellung."
type: docs
weight: 130
url: /de/net/aspose.gis.geometries/geometry/astext/
---
## AsText() {#astext}

Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung.

```csharp
public string AsText()
```

### Rückgabewert

Well-Known Text-Darstellung dieser Geometrie.

## Bemerkungen

Die Ausgabe dieser Methode erfolgt in der Iso WKT-Variante. Das Standard‑Zahlenformat ist [`General`](../../../aspose.gis/numericformat/general/) (mit "0"‑Genauigkeit).

### Siehe auch

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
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
| NotSupportedException | Geometry kann nicht in der angeforderten WKT-Variante dargestellt werden. Derzeit tritt dies auf, wenn [`HasCurveGeometry`](../hascurvegeometry/) der Geometrie `true` ist und die WKT-Variante SimpleFeatureAccessOutdated ist. |
| ArgumentOutOfRangeException | *variant* ist kein gültiges [`WktVariant`](../../wktvariant/). |

## Bemerkungen

Das Standard‑Zahlenformat ist [`General`](../../../aspose.gis/numericformat/general/) (mit Präzision "0").

### Siehe auch

* enum [WktVariant](../../wktvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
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
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


