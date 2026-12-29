---
title: "DatabaseQueryDataSourceBuilder.GeometryField"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo DatabaseQueryDataSourceBuilder. Configura il nome del campo da cui verrà estratta la geometria"
type: docs
weight: 40
url: /it/net/aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/
---
## DatabaseQueryDataSourceBuilder.GeometryField method

Configura il nome del campo da cui verrà estratta la geometria.

```csharp
public DatabaseQueryDataSourceBuilder GeometryField(string name)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | String | Nome del campo geometria. |

### Valore di ritorno

[`DatabaseQueryDataSourceBuilder`](../)

## Osservazioni

Formato binario attualmente supportato, cioè sul lato database i metodi sono ST_AsBinary, ST_AsWKB, ST_AsEWKB. E se si utilizzano metodi diversi da Extended WKB, che già contiene l'id srs (srid), è necessario usare un campo aggiuntivo con le informazioni srid e configurarlo tramite [`SridField`](../sridfield/).

### Vedi anche

* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


