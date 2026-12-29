---
title: "VectorLayer.NearestTo"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "VectorLayer-Methode. Gibt das dem angegebenen Koordinatenwert nächstgelegene Feature zurück"
type: docs
weight: 170
url: /de/net/aspose.gis/vectorlayer/nearestto/
---
## NearestTo(double, double) {#nearestto_1}

Ermittelt das nächstgelegene Feature zu den angegebenen Koordinaten.

```csharp
public Feature NearestTo(double x, double y)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| x | Double | X der Koordinate. |
| y | Double | Y der Koordinate. |

### Rückgabewert

Das dem angegebenen Koordinatenwert nächstgelegene Feature.

### Siehe auch

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## NearestTo(IPoint) {#nearestto}

Ermittelt das nächstgelegene Feature zum angegebenen Punkt.

```csharp
public Feature NearestTo(IPoint point)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| point | IPoint | Der Punkt. |

### Rückgabewert

Das dem angegebenen Punkt nächstgelegene Feature.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Punkt ist `null`. |
| ArgumentException | Punkt ist leer oder ungültig. |

### Siehe auch

* class [Feature](../../feature/)
* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


