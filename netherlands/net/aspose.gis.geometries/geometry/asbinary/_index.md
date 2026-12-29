---
title: "Geometry.AsBinary"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Zet deze geometrie om naar zijn WellKnown Binary-representatie"
type: docs
weight: 110
url: /nl/net/aspose.gis.geometries/geometry/asbinary/
---
## AsBinary() {#asbinary}

Zet deze geometrie om naar zijn Well-Known Binary-representatie.

```csharp
public byte[] AsBinary()
```

### Retourwaarde

Well-Known Binary-representatie van deze geometrie.

## Opmerkingen

Uitvoer van deze methode is in Iso WKB-variant.

### Zie ook

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

Zet deze geometrie om naar zijn Well-Known Binary-representatie.

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| variant | WkbVariant | Well-Known Binary-variant om te gebruiken. |

### Retourwaarde

Well-Known Binary-representatie van deze geometrie.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| NotSupportedException | Geometry kan niet worden weergegeven in de gevraagde WKB-variant. Momenteel gebeurt dit wanneer [`HasCurveGeometry`](../hascurvegeometry/) van de geometrie `true` is en de WKB-variant SimpleFeatureAccessOutdated is. |
| ArgumentOutOfRangeException | *variant* is geen geldige [`WkbVariant`](../../wkbvariant/). |

### Zie ook

* enum [WkbVariant](../../wkbvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


