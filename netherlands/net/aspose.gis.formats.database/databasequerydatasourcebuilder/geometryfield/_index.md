---
title: "DatabaseQueryDataSourceBuilder.GeometryField"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "DatabaseQueryDataSourceBuilder method. Configureren van de naam van het veld waaruit de geometrie wordt geëxtraheerd"
type: docs
weight: 40
url: /nl/net/aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/
---
## DatabaseQueryDataSourceBuilder.GeometryField method

Configureert de naam van het veld waaruit de geometrie wordt geëxtraheerd.

```csharp
public DatabaseQueryDataSourceBuilder GeometryField(string name)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | String | Naam van geometrieveld. |

### Retourwaarde

[`DatabaseQueryDataSourceBuilder`](../)

## Opmerkingen

Momenteel ondersteund binair formaat, d.w.z. aan de databasekant zijn de methoden ST_AsBinary, ST_AsWKB, ST_AsEWKB. En als u methoden gebruikt anders dan Extended WKB, die al een srs-id (srid) bevat, moet u een extra veld met srid-informatie gebruiken en dit configureren via [`SridField`](../sridfield/).

### Zie ook

* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


