---
title: "FileGdbOptions.GeometryFieldName"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileGdbOptions Eigenschaft. Name des Geometriefelds"
type: docs
weight: 50
url: /de/net/aspose.gis.formats.filegdb/filegdboptions/geometryfieldname/
---
## FileGdbOptions.GeometryFieldName property

Name des Geometriefeldes.

```csharp
public string GeometryFieldName { get; set; }
```

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Der Wert ist kein gültiger Feldname. Ein gültiger Feldname muss: Nicht `null` sein und nicht leer sein, mit einem lateinischen Buchstaben oder Unterstrich beginnen und nur lateinische Buchstaben, Ziffern oder Unterstriche enthalten. |

## Bemerkungen

Dies ist eine Erstellungsoption und beeinflusst das Lesen und Bearbeiten nicht. Definiert den Namen des Geometriefelds (Spalte). Standard ist "SHAPE". Wenn ein Attribut in [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) denselben Namen wie der Wert dieser Eigenschaft hat, wird dieses Attribut umbenannt.

### Siehe auch

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


