---
title: "Map.Extent"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Map-eigenschap. Specificeert de grenzen van de kaart die moet worden gerenderd. Indien ingesteld op null wordt de extent berekend tijdens het renderen om alle geometrieën in alle lagen op te nemen."
type: docs
weight: 40
url: /nl/net/aspose.gis.rendering/map/extent/
---
## Map.Extent property

Specificeert de grenzen van de kaart om te renderen. Indien ingesteld op `null`, wordt de omvang berekend tijdens het renderen om alle geometrieën in alle lagen op te nemen.

```csharp
public Extent Extent { get; set; }
```

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentException | [`IsValid`](../../../aspose.gis/extent/isvalid/) is `false`.[`Width`](../../../aspose.gis/extent/width/) is kleiner dan of gelijk aan nul.[`Height`](../../../aspose.gis/extent/height/) is kleiner dan of gelijk aan nul.[`SpatialReferenceSystem`](../../../aspose.gis/extent/spatialreferencesystem/) is `null`. |

## Opmerkingen

Als het ruimtelijk referentiesysteem van de extent niet gelijk is aan het ruimtelijk referentiesysteem van de kaart, wordt de extent tijdens het renderen getransformeerd naar het doel-ruimtelijk referentiesysteem.

### Zie ook

* class [Extent](../../../aspose.gis/extent/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


