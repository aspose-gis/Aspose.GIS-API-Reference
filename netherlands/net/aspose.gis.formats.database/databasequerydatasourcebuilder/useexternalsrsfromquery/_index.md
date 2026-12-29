---
title: "DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "DatabaseQueryDataSourceBuilder-methode. Stelt u in staat de gegevensbron te configureren om derde-partij ruimtelijke referentiesysteemgegevens te gebruiken, waarbij de vooraf geïnstalleerde gegevens in de Aspose.GIS-bibliotheek worden omzeild."
type: docs
weight: 60
url: /nl/net/aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/
---
## DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery method

Staat u toe om de gegevensbron te configureren om gegevens van een derde‑partij ruimtelijk referentiesysteem te gebruiken, waarbij de vooraf geïnstalleerde gegevens in de Aspose.GIS‑bibliotheek worden omzeild.

```csharp
public DatabaseExternalSrsSettingsBuilder UseExternalSrsFromQuery(string srsQuery)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| srsQuery | String | Query om informatie op te halen over extra ruimtelijke coördinatensystemen die worden gebruikt in de hoofdquery om features op te halen. |

### Retourwaarde

[`DatabaseExternalSrsSettingsBuilder`](../../databaseexternalsrssettingsbuilder/)

## Opmerkingen

Het is belangrijk te weten dat in het geval van afwezigheid in de lijst van ruimtelijke referentiesystemen die vooraf uit de database zijn gehaald maar in de hoofdquery worden gebruikt, de bibliotheek zal proberen het ingebouwde srs te gebruiken. Voorbeeldquery: SELECT auth_srid, srtext FROM spatial_ref_sys WHERE srid = 4284

### Zie ook

* class [DatabaseExternalSrsSettingsBuilder](../../databaseexternalsrssettingsbuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


