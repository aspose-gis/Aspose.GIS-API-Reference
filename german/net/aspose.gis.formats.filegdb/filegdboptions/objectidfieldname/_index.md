---
title: "FileGdbOptions.ObjectIdFieldName"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileGdbOptions Eigenschaft. Name des Objekt‑ID‑Felds"
type: docs
weight: 90
url: /de/net/aspose.gis.formats.filegdb/filegdboptions/objectidfieldname/
---
## FileGdbOptions.ObjectIdFieldName property

Name des Objekt‑ID‑Feldes.

```csharp
public string ObjectIdFieldName { get; set; }
```

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Der Wert ist kein gültiger Feldname. Ein gültiger Feldname muss: Nicht `null` sein und nicht leer sein, mit einem lateinischen Buchstaben oder Unterstrich beginnen und nur lateinische Buchstaben, Ziffern oder Unterstriche enthalten. |

## Bemerkungen

Dies ist eine Erstellungsoption und beeinflusst das Lesen und Bearbeiten nicht. Definiert den Namen des Objekt‑ID‑Felds (Spalte). Standard ist "OBJECTID". Wenn ein Attribut in [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) denselben Namen wie der Wert dieser Eigenschaft hat, wird dieses Attribut umbenannt.

### Siehe auch

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


