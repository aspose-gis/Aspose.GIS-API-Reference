---
title: "Extent.Contains"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Extent-methode. Bepaalt of dit extent een coördinaat bevat die door de argumenten is gedefinieerd."
type: docs
weight: 120
url: /nl/net/aspose.gis/extent/contains/
---
## Contains(double, double) {#contains_2}

Bepaalt of deze extent een coördinaat bevat dat door de argumenten is gedefinieerd.

```csharp
public bool Contains(double x, double y)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| x | Double | X van de coördinaat. |
| y | Double | Y van de coördinaat. |

### Retourwaarde

Waarde, die aangeeft of de coördinaat zich binnen de begrenzingsdoos bevindt.

## Opmerkingen

Coördinaten die zich op de grenzen van deze [`Extent`](../) bevinden, worden beschouwd als inbegrepen door deze [`Extent`](../).

### Zie ook

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(Extent) {#contains}

Bepaalt of deze extent het argument bevat.

```csharp
public bool Contains(Extent extent)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| extent | Extent | Een ander extent. |

### Retourwaarde

Waarde, die aangeeft of dit gebied het argument bevat.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van dit extent en het argument zijn beide niet `null` en niet gelijk aan elkaar. |

## Opmerkingen

Coördinaten die zich op de grenzen van deze [`Extent`](../) bevinden, worden beschouwd als inbegrepen door deze [`Extent`](../). Om deze reden worden gelijke gebieden beschouwd als elkaar te bevatten.

### Zie ook

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(IGeometry) {#contains_1}

Bepaalt of deze extent het argument bevat.

```csharp
public bool Contains(IGeometry geometry)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| geometrie | IGeometry | Een geometrie om te testen op insluiting. |

### Retourwaarde

Waarde, die aangeeft of dit gebied het argument bevat.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van dit extent en het argument zijn beide niet `null` en niet gelijk aan elkaar. |

## Opmerkingen

Coördinaten die zich op de grenzen van deze [`Extent`](../) bevinden, worden beschouwd als inbegrepen door deze [`Extent`](../).

### Zie ook

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


