---
title: "Interfaccia IFromDefinitionDataSource"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Interfaccia Aspose.Gis.Formats.Database.FromDefinition.IFromDefinitionDataSource. Fornisce la possibilità di leggere dati geospaziali dal database tramite LINQ e aggiornarli"
type: docs
weight: 1770
url: /it/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/
---
## IFromDefinitionDataSource interface

Fornisce la capacità di leggere dati geospaziali dal database tramite LINQ e di aggiornarli.

```csharp
public interface IFromDefinitionDataSource
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Layer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/) { get; } | Proprietà che restituisce un oggetto che implementa un IQueryable che consente di eseguire query LINQ su un database. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [GetEmptyLayer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/getemptylayer/)() | Consente di creare un layer vuoto. Questo può essere utile quando si aggiunge un nuovo record al database. Ma in seguito il layer può essere usato per modificare i record appena aggiunti. |
| [SubmitChangesAsync](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/submitchangesasync/)() | Consente di salvare la modifica accumulata nell'ultimo livello estratto. |
| [UseConnection](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/useconnection/)(DbConnection) | Configurazione obbligatoria, connessione corrente. |
| [UseTransaction](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/usetransaction/)(DbTransaction) | Non è un'impostazione obbligatoria, nel caso sia necessario eseguire una serie di operazioni all'interno di una transazione. |

### Vedi anche

* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../aspose.gis.formats.database.fromdefinition/)
* assembly [Aspose.GIS](../../)


