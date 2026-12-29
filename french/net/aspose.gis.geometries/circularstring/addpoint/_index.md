---
title: "CircularString.AddPoint"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode CircularString. Ajoute un point à la fin de la chaîne circulaire"
type: docs
weight: 120
url: /fr/net/aspose.gis.geometries/circularstring/addpoint/
---
## AddPoint(IPoint) {#addpoint}

Ajoute un point à la fin de la chaîne circulaire.

```csharp
public void AddPoint(IPoint point)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| point | IPoint | Le point à ajouter. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L’argument est `null`. |
| ArgumentException | L’argument est vide (son [`IsEmpty`](../../igeometry/isempty/) est `true`). |
| ArgumentException | `[SpatialReferenceSystem](../../igeometry/spatialreferencesystem/) de cette géométrie et [SpatialReferenceSystem](../spatialreferencesystem/) de l'argument ne sont pas `null` et ne sont pas égaux l'un à l'autre. |

### Voir aussi

* interface [IPoint](../../ipoint/)
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double) {#addpoint_1}

Ajoute un point à la fin de la chaîne circulaire.

```csharp
public void AddPoint(double x, double y)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| x | Double | La valeur pour la coordonnée X. |
| y | Double | La valeur pour la coordonnée Y. |

### Voir aussi

* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double) {#addpoint_2}

Ajoute un point à la fin de la chaîne circulaire.

```csharp
public void AddPoint(double x, double y, double z)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| x | Double | La valeur pour la coordonnée X. |
| y | Double | La valeur pour la coordonnée Y. |
| z | Double | La valeur pour la coordonnée Z. |

### Voir aussi

* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double, double) {#addpoint_3}

Ajoute un point à la fin de la chaîne circulaire.

```csharp
public void AddPoint(double x, double y, double z, double m)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| x | Double | La valeur pour la coordonnée X. |
| y | Double | La valeur pour la coordonnée Y. |
| z | Double | La valeur pour la coordonnée Z. |
| m | Double | La valeur pour la coordonnée M. |

### Voir aussi

* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)


