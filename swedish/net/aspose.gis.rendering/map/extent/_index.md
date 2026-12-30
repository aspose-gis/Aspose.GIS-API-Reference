---
title: "Map.Extent"
second_title: "Aspose.GIS för .NET API-referens"
description: "Map‑egenskap. Anger gränserna för kartan som ska renderas. Om den är satt till null beräknas extent under rendering för att inkludera alla geometrier i alla lager"
type: docs
weight: 40
url: /sv/net/aspose.gis.rendering/map/extent/
---
## Map.Extent property

Anger gränserna för kartan som ska renderas. Om den är satt till `null` beräknas omfattningen under rendering för att inkludera alla geometrier i alla lager.

```csharp
public Extent Extent { get; set; }
```

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | [`IsValid`](../../../aspose.gis/extent/isvalid/) är `false`.[`Width`](../../../aspose.gis/extent/width/) är mindre än eller lika med noll.[`Height`](../../../aspose.gis/extent/height/) är mindre än eller lika med noll.[`SpatialReferenceSystem`](../../../aspose.gis/extent/spatialreferencesystem/) är `null`. |

## Anmärkningar

Om det rumsliga referenssystemet för extent inte är lika med det rumsliga referenssystemet för kartan, transformeras extent till mål‑referenssystemet under rendering.

### Se även

* class [Extent](../../../aspose.gis/extent/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


