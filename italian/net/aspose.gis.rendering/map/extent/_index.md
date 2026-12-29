---
title: "Map.Extent"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà Map. Specifica i limiti della mappa da renderizzare. Se impostata a null l'estensione è calcolata durante il rendering per includere tutte le geometrie in tutti i layer."
type: docs
weight: 40
url: /it/net/aspose.gis.rendering/map/extent/
---
## Map.Extent property

Specifica i limiti della mappa da renderizzare. Se impostato a `null`, l'estensione è calcolata durante il rendering per includere tutte le geometrie in tutti i livelli.

```csharp
public Extent Extent { get; set; }
```

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | [`IsValid`](../../../aspose.gis/extent/isvalid/) è `false`.[`Width`](../../../aspose.gis/extent/width/) è minore o uguale a zero.[`Height`](../../../aspose.gis/extent/height/) è minore o uguale a zero.[`SpatialReferenceSystem`](../../../aspose.gis/extent/spatialreferencesystem/) è `null`. |

## Osservazioni

Se il sistema di riferimento spaziale dell'estensione non è uguale al sistema di riferimento spaziale della mappa, l'estensione viene trasformata nel sistema di riferimento spaziale di destinazione durante il rendering.

### Vedi anche

* class [Extent](../../../aspose.gis/extent/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


