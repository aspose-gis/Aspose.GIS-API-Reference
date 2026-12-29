---
title: "Schnittstelle IFromDefinitionDataSource"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Formats.Database.FromDefinition.IFromDefinitionDataSource Schnittstelle. Bietet die Möglichkeit, geospatiale Daten aus der Datenbank über LINQ zu lesen und zu aktualisieren."
type: docs
weight: 1770
url: /de/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/
---
## IFromDefinitionDataSource interface

Ermöglicht das Lesen von Geodaten aus der Datenbank über LINQ und deren Aktualisierung.

```csharp
public interface IFromDefinitionDataSource
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Layer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/) { get; } | Eigenschaft, die ein Objekt zurückgibt, das ein IQueryable implementiert und LINQ‑Abfragen gegen eine Datenbank ermöglicht. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [GetEmptyLayer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/getemptylayer/)() | Ermöglicht das Erstellen einer leeren Ebene. Dies kann nützlich sein, wenn nur ein neuer Datensatz zur Datenbank hinzugefügt wird. Später kann die Ebene jedoch verwendet werden, um neu hinzugefügte Datensätze zu bearbeiten. |
| [SubmitChangesAsync](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/submitchangesasync/)() | Ermöglicht das Speichern der im zuletzt extrahierten Layer gesammelten Änderungen. |
| [UseConnection](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/useconnection/)(DbConnection) | Erforderliche Konfiguration, aktuelle Verbindung. |
| [UseTransaction](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/usetransaction/)(DbTransaction) | Keine zwingende Einstellung, falls es notwendig ist, eine Reihe von Vorgängen innerhalb einer Transaktion auszuführen. |

### Siehe auch

* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../aspose.gis.formats.database.fromdefinition/)
* assembly [Aspose.GIS](../../)


