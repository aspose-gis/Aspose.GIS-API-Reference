---
title: "Geometry.Within"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry-metod. Avgör om denna geometri ligger inom ett specificerat område"
type: docs
weight: 450
url: /sv/net/aspose.gis.geometries/geometry/within/
---
## Within(Extent) {#within}

Bestämmer om den här geometrin ligger inom en angiven omfattning.

```csharp
public bool Within(Extent extent)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| utbredning | Utbredning | Omfånget. |

### Returvärde

`true` om denna geometri ligger inom området; `false` annars.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |

### Se även

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

Bestämmer om den här geometrin ligger inom en angiven geometri.

```csharp
public bool Within(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri. |

### Returvärde

`true` om denna geometri är "spatialt inom" en annan geometri. `false` annars.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | En av geometrierna är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

## Anmärkningar

Denna metod testar om en geometri ligger inom en annan med avseende på DE-9IM-intersectionsmatrisen. En geometri är inom en annan om den andra geometrin innehåller varje punkt i geometrin och geometrins inre skär varandra. Denna metod är ekvivalent med:

```csharp
this.Relate(other, "T*F**F***");
```

Se OpenGIS Simple Features Specification för mer detaljer om DE-9IM och relationen "spatialt inom".

### Se även

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


