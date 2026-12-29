---
title: "TopoJsonOptions.DefaultObjectName"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "TopoJsonOptions-Eigenschaft. Name des Objekts, in das Features standardmäßig eingefügt werden"
type: docs
weight: 20
url: /de/net/aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/
---
## TopoJsonOptions.DefaultObjectName property

Name des Objekts, in das Features standardmäßig eingefügt werden.

```csharp
public string DefaultObjectName { get; set; }
```

## Bemerkungen

Dies ist eine Schreiboption – sie wirkt sich nicht auf das Lesen aus. TopoJSON kann beliebig viele benannte Objekte enthalten. Jedes dieser Objekte kann mehrere Features enthalten. Um anzugeben, in welches Objekt Ihr Feature eingefügt werden soll, verwenden Sie die Eigenschaft [`ObjectNameAttribute`](../objectnameattribute/). Wenn das Attribut mit dem Namen [`ObjectNameAttribute`](../objectnameattribute/) `null` ist oder für ein Feature nicht gesetzt wurde, wird dieses Feature zu dem Objekt mit dem Namen `DefaultObjectName` hinzugefügt. Wenn das Attribut mit dem Namen [`ObjectNameAttribute`](../objectnameattribute/) nicht in der [`Attributes`](../../../aspose.gis/vectorlayer/attributes/)-Sammlung vorhanden ist, werden alle Features in das Objekt mit dem Namen [`ObjectNameAttribute`](../objectnameattribute/) eingefügt. Der Standardwert ist "unnamed".

### Siehe auch

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


