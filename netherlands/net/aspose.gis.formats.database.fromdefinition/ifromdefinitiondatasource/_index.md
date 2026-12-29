---
title: "Interface IFromDefinitionDataSource"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Formats.Database.FromDefinition.IFromDefinitionDataSource interface. Biedt de mogelijkheid om geospatiale gegevens uit de database te lezen via LINQ en deze bij te werken"
type: docs
weight: 1770
url: /nl/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/
---
## IFromDefinitionDataSource interface

Biedt de mogelijkheid om georuimtelijke gegevens uit de database te lezen via LINQ en deze bij te werken.

```csharp
public interface IFromDefinitionDataSource
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Layer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/) { get; } | Eigenschap die een object retourneert dat een IQueryable implementeert en waarmee LINQ-query's tegen een database kunnen worden uitgevoerd. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [GetEmptyLayer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/getemptylayer/)() | Staat toe een lege laag te maken. Dit kan nuttig zijn bij het toevoegen van een nieuw record aan de database. Maar later kan de laag worden gebruikt om nieuw toegevoegde records te bewerken. |
| [SubmitChangesAsync](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/submitchangesasync/)() | Staat toe om de wijziging op te slaan die zich heeft opgestapeld in de laatst geëxtraheerde laag. |
| [UseConnection](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/useconnection/)(DbConnection) | Verplichte configuratie, huidige verbinding. |
| [UseTransaction](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/usetransaction/)(DbTransaction) | Geen verplichte instelling, voor het geval het nodig is een reeks bewerkingen binnen een transactie uit te voeren. |

### Zie ook

* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../aspose.gis.formats.database.fromdefinition/)
* assembly [Aspose.GIS](../../)


