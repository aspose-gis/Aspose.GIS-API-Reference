---
title: "IGeometry.AsText"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry-methode. Zet deze geometrie om naar zijn WellKnown Text-representatie"
type: docs
weight: 120
url: /nl/net/aspose.gis.geometries/igeometry/astext/
---
## AsText() {#astext}

Zet deze geometrie om naar zijn Well-Known Text-representatie.

```csharp
public string AsText()
```

### Retourwaarde

Well-Known Text-representatie van deze geometrie.

## Opmerkingen

De uitvoer van deze methode is in de Iso WKT-variant.

### Zie ook

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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
| NotSupportedException | De geometrie wordt niet ondersteund door de gevraagde WKT-variant. De volgende geometrieën worden alleen ondersteund door de Iso WKT-variant: [`CircularString`](../../circularstring/)[`CompoundCurve`](../../compoundcurve/)[`CurvePolygon`](../../curvepolygon/)[`MultiCurve`](../../multicurve/)[`MultiSurface`](../../multisurface/) Alle andere geometrieën worden door elke WKT-variant ondersteund. |
| ArgumentOutOfRangeException | *variant* is geen geldige [`WktVariant`](../../wktvariant/). |

### Zie ook

* enum [WktVariant](../../wktvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


