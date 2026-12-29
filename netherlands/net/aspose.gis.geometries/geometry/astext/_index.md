---
title: "Geometry.AsText"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Zet deze geometrie om naar zijn WellKnown Text-representatie"
type: docs
weight: 130
url: /nl/net/aspose.gis.geometries/geometry/astext/
---
## AsText() {#astext}

Zet deze geometrie om naar zijn Well-Known Text-representatie.

```csharp
public string AsText()
```

### Retourwaarde

Well-Known Text-representatie van deze geometrie.

## Opmerkingen

De uitvoer van deze methode is in Iso WKT-variant. Het standaard numerieke formaat is [`General`](../../../aspose.gis/numericformat/general/) (met "0" precisie).

### Zie ook

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

Zet deze geometrie om naar zijn Well-Known Text-representatie.

```csharp
public string AsText(WktVariant variant)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| variant | WktVariant | Well-Known Text-variant om te gebruiken. |

### Retourwaarde

Well-Known Text-representatie van deze geometrie.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| NotSupportedException | Geometrie kan niet worden weergegeven in de gevraagde WKT-variant. Dit gebeurt momenteel wanneer [`HasCurveGeometry`](../hascurvegeometry/) van de geometrie `true` is en de WKT-variant SimpleFeatureAccessOutdated is. |
| ArgumentOutOfRangeException | *variant* is geen geldige [`WktVariant`](../../wktvariant/). |

## Opmerkingen

Het standaard numerieke formaat is [`General`](../../../aspose.gis/numericformat/general/) (met "0" precisie).

### Zie ook

* enum [WktVariant](../../wktvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

Zet deze geometrie om naar zijn Well-Known Text-representatie.

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| variant | WktVariant | Well-Known Text-variant om te gebruiken. |
| format | NumericFormat | Coördinaatformaat voor conversie naar string. Zie de [`NumericFormat`](../../../aspose.gis/numericformat/) om deze te verkrijgen. |

### Retourwaarde

Well-Known Text-representatie van deze geometrie.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| NotSupportedException | Geometrie kan niet worden weergegeven in de gevraagde WKT-variant. Dit gebeurt momenteel wanneer [`HasCurveGeometry`](../hascurvegeometry/) van de geometrie `true` is en de WKT-variant SimpleFeatureAccessOutdated is. |
| ArgumentOutOfRangeException | *variant* is geen geldige [`WktVariant`](../../wktvariant/). |

### Zie ook

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


