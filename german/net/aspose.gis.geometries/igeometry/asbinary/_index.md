---
title: "IGeometry.AsBinary"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry-Methode. Übersetzt diese Geometrie in ihre WellKnown-Binary-Darstellung"
type: docs
weight: 100
url: /de/net/aspose.gis.geometries/igeometry/asbinary/
---
## AsBinary() {#asbinary}

Übersetzt diese Geometrie in ihre Well‑Known‑Binary‑Darstellung.

```csharp
public byte[] AsBinary()
```

### Rückgabewert

Well-Known Binary-Darstellung dieser Geometrie.

## Bemerkungen

Die Ausgabe dieser Methode ist in der Iso WKB-Variante.

### Siehe auch

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

Übersetzt diese Geometrie in ihre Well‑Known‑Binary‑Darstellung.

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Variante | WkbVariant | Zu verwendende Well-Known Binary-Variante. |

### Rückgabewert

Well-Known Binary-Darstellung dieser Geometrie.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| NotSupportedException | Geometry kann nicht in der angeforderten WKB-Variante dargestellt werden. Derzeit tritt dies auf, wenn [`HasCurveGeometry`](../hascurvegeometry/) der Geometrie `true` ist und die WKB-Variante SimpleFeatureAccessOutdated ist. |
| ArgumentOutOfRangeException | *variant* ist kein gültiger [`WkbVariant`](../../wkbvariant/). |

### Siehe auch

* enum [WkbVariant](../../wkbvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


