---
title: "VectorLayer.NearestTo"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode VectorLayer. Obtient l'entité la plus proche de la coordonnée fournie"
type: docs
weight: 170
url: /fr/net/aspose.gis/vectorlayer/nearestto/
---
## NearestTo(double, double) {#nearestto_1}

Obtient le feature le plus proche de la coordonnée fournie.

```csharp
public Feature NearestTo(double x, double y)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| x | Double | X de la coordonnée. |
| y | Double | Y de la coordonnée. |

### Valeur de retour

L'entité la plus proche de la coordonnée fournie.

### Voir aussi

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## NearestTo(IPoint) {#nearestto}

Obtient le feature le plus proche du point fourni.

```csharp
public Feature NearestTo(IPoint point)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| point | IPoint | Le point. |

### Valeur de retour

L'entité la plus proche du point fourni.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le point est `null`. |
| ArgumentException | Le point est vide ou non valide. |

### Voir aussi

* class [Feature](../../feature/)
* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


