---
title: "Extent.Contains"
second_title: "Aspose.GIS för .NET API-referens"
description: "Extent-metod. Bestämmer om detta område innehåller en koordinat som definieras av argumenten"
type: docs
weight: 120
url: /sv/net/aspose.gis/extent/contains/
---
## Contains(double, double) {#contains_2}

Bestämmer om denna utbredning innehåller en koordinat som definieras av argumenten.

```csharp
public bool Contains(double x, double y)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| x | Double | X för koordinaten. |
| y | Double | Y för koordinaten. |

### Returvärde

Värde som anger om koordinaten är inom begränsningsrutan.

## Anmärkningar

Koordinater som ligger på gränserna för detta [`Extent`](../) anses vara innehållna av detta [`Extent`](../).

### Se även

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(Extent) {#contains}

Bestämmer om denna utbredning innehåller argumentet.

```csharp
public bool Contains(Extent extent)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| utbredning | Utbredning | Ett annat extent. |

### Returvärde

Värde som anger om detta område innehåller argumentet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) för detta extent och argumentet är båda inte `null` och inte lika med varandra. |

## Anmärkningar

Koordinater som ligger på gränserna för detta [`Extent`](../) anses vara innehållna av detta [`Extent`](../). Av den anledningen anses lika områden innehålla varandra.

### Se även

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(IGeometry) {#contains_1}

Bestämmer om denna utbredning innehåller argumentet.

```csharp
public bool Contains(IGeometry geometry)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| geometri | IGeometry | En geometri för att testa innehåll. |

### Returvärde

Värde som anger om detta område innehåller argumentet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) för detta extent och argumentet är båda inte `null` och inte lika med varandra. |

## Anmärkningar

Koordinater som ligger på gränserna för detta [`Extent`](../) anses vara innehållna av detta [`Extent`](../).

### Se även

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


