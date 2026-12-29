---
title: "VectorLayer.NearestTo"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "VectorLayer methode. Haalt de dichtstbijzijnde feature op voor de opgegeven coördinaat"
type: docs
weight: 170
url: /nl/net/aspose.gis/vectorlayer/nearestto/
---
## NearestTo(double, double) {#nearestto_1}

Haalt de dichtstbijzijnde feature op voor de opgegeven coördinaat.

```csharp
public Feature NearestTo(double x, double y)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| x | Double | X van de coördinaat. |
| y | Double | Y van de coördinaat. |

### Retourwaarde

De dichtstbijzijnde feature voor de opgegeven coördinaat.

### Zie ook

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## NearestTo(IPoint) {#nearestto}

Haalt de dichtstbijzijnde feature op voor het opgegeven punt.

```csharp
public Feature NearestTo(IPoint point)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| punt | IPoint | Het punt. |

### Retourwaarde

De dichtstbijzijnde feature voor het opgegeven punt.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Punt is `null`. |
| ArgumentException | Punt is leeg of niet geldig. |

### Zie ook

* class [Feature](../../feature/)
* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


