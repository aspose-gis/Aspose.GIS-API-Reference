---
title: "Geometry.Relate"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry-Methode. Bestimmt, ob die DE9IM-Schnittmatrix dieser Geometrie und einer angegebenen Geometrie dem bereitgestellten Muster entspricht."
type: docs
weight: 300
url: /de/net/aspose.gis.geometries/geometry/relate/
---
## Geometry.Relate method

Bestimmt, ob die DE-9IM-Schnittmatrix dieser Geometrie und einer angegebenen Geometrie dem bereitgestellten Muster entspricht.

```csharp
public bool Relate(IGeometry other, string intersectionPatternMatrix)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie. |
| intersectionPatternMatrix | String | Ein Muster zum Abgleichen. Dies sollte ein String mit einer Länge von 9 sein. Jeder Charakter des Strings stellt die erwartete Dimension einer Schnittstelle dar: Zeichen 0 – zwischen den Innenräumen der Geometrien. Zeichen 1 – zwischen dem Innenraum dieser Geometrie und der Grenze einer anderen Geometrie. Zeichen 2 – zwischen dem Innenraum dieser Geometrie und dem Äußeren einer anderen Geometrie. Zeichen 3 – zwischen der Grenze dieser Geometrie und dem Innenraum einer anderen Geometrie. Zeichen 4 – zwischen den Grenzen der Geometrien. Zeichen 5 – zwischen der Grenze dieser Geometrie und dem Äußeren einer anderen Geometrie. Zeichen 6 – zwischen dem Äußeren dieser Geometrie und dem Innenraum einer anderen Geometrie. Zeichen 7 – zwischen dem Äußeren dieser Geometrie und der Grenze einer anderen Geometrie. Zeichen 8 – zwischen den Äußeren der Geometrien. Mögliche Werte jedes Zeichens sind: * – beliebiger Wert; F – keine Schnittmenge; T – irgendeine Schnittmenge; 0 – Punkt‑Schnitt (z. B. gemeinsamer Punkt); 1 – Linien‑Schnitt (z. B. gemeinsames Liniensegment); 2 – Flächen‑Schnitt (z. B. gemeinsamer Teil eines Polygons). Zum Beispiel bedeutet das Schnittmuster "F0*******", dass es keine Schnittmenge zwischen den Innenräumen der Geometrien geben darf und die Schnittmenge zwischen den Grenzen der Geometrien ein Punkt sein muss. Siehe OpenGIS Simple Features Specification für weitere Details zum Schnittmatrix‑Muster. |

### Rückgabewert

`true` wenn diese Schnittmatrix dem Muster entspricht; `false` sonst.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | *other* ist `null`. |
| ArgumentException | Eine der Geometrien ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um die Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

## Bemerkungen

Diese Methode erstellt die DE-9IM-Schnittmatrix und vergleicht sie mit dem Muster. Siehe OpenGIS Simple Features Specification für weitere Details zur DE-9IM-Schnittmatrix.

## Beispiele

Der folgende Code:

```csharp
geometry.Relate(other, "T*F**FFF*");
```

erkennt, ob Geometrien räumlich gleich sind.

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


