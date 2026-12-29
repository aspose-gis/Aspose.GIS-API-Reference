---
title: "Extent.Grow"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Extent-methode. Vergroot dit extent zodat het het argument omvat."
type: docs
weight: 160
url: /nl/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

Vergroot deze extent zodat het argument wordt opgenomen.

```csharp
public void Grow(Extent extent)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| extent | Extent | Andere extent. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van dit extent en het argument zijn beide niet `null` en niet gelijk aan elkaar. |

## Opmerkingen

Als [`SpatialReferenceSystem`](../spatialreferencesystem/) van deze SRS `null` is, wordt deze bijgewerkt met de SRS van het argument.

### Zie ook

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

Vergroot deze extent zodat het opgegeven punt wordt opgenomen.

```csharp
public void Grow(double x, double y)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| x | Double | X-coördinaat om op te nemen. |
| y | Double | Y-coördinaat om op te nemen. |

### Zie ook

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


