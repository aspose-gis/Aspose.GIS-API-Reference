---
title: "DatabaseQueryDataSourceBuilder.GeometryField"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "DatabaseQueryDataSourceBuilder-Methode. Konfiguriert den Namen des Feldes, aus dem die Geometrie extrahiert wird"
type: docs
weight: 40
url: /de/net/aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/
---
## DatabaseQueryDataSourceBuilder.GeometryField method

Konfiguriert den Namen des Feldes, aus dem die Geometrie extrahiert wird.

```csharp
public DatabaseQueryDataSourceBuilder GeometryField(string name)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Name | String | Name des Geometriefeldes. |

### Rückgabewert

[`DatabaseQueryDataSourceBuilder`](../)

## Bemerkungen

Derzeit unterstütztes Binärformat, d. h. auf der Datenbankseite sind die Methoden ST_AsBinary, ST_AsWKB, ST_AsEWKB. Und wenn Sie Methoden außer Extended WKB verwenden, die bereits eine srs‑ID (srid) enthält, sollten Sie ein zusätzliches Feld mit srid‑Informationen verwenden und es über [`SridField`](../sridfield/) konfigurieren.

### Siehe auch

* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


