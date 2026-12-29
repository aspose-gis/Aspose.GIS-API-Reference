---
title: "FileGdbOptions.EnsureValidCoordinatesRange"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FileGdbOptions-eigenschap. Of coördinaten binnen het geldige bereik moeten liggen"
type: docs
weight: 30
url: /nl/net/aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/
---
## FileGdbOptions.EnsureValidCoordinatesRange property

Of coördinaten binnen het geldige bereik moeten liggen.

```csharp
public bool EnsureValidCoordinatesRange { get; set; }
```

## Opmerkingen

Dit is een creatie‑optie en heeft geen invloed op lezen en bewerken. Indien ingesteld op `true` wordt er een uitzondering gegooid bij een poging om een coördinaat met waarden buiten het geldige bereik te schrijven. Indien ingesteld op `false` wordt zo’n coördinaat stilletjes geschreven. Het geldige bereik wordt gedefinieerd door [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/). Raadpleeg de documentatie van [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) om te lezen hoe het geldige bereik wordt bepaald aan de hand van het coördinatenprecisie‑raster. Standaard is `false`.

### Zie ook

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


