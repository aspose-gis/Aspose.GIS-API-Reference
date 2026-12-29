---
title: "TopoJsonOptions.DefaultObjectName"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà TopoJsonOptions. Nome dell'oggetto in cui le feature vengono inserite per impostazione predefinita"
type: docs
weight: 20
url: /it/net/aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/
---
## TopoJsonOptions.DefaultObjectName property

Nome dell'oggetto in cui le feature vengono inserite per impostazione predefinita.

```csharp
public string DefaultObjectName { get; set; }
```

## Osservazioni

Questa è un'opzione di scrittura - non influisce sulla lettura. TopoJSON può contenere un numero qualsiasi di oggetti nominati. Ogni oggetto di questo tipo può contenere più feature. Per specificare in quale oggetto inserire la tua feature, utilizza la proprietà [`ObjectNameAttribute`](../objectnameattribute/). Se l'attributo con nome [`ObjectNameAttribute`](../objectnameattribute/) è `null` o non impostato per qualche feature, quella feature viene aggiunta all'oggetto con il nome `DefaultObjectName`. Se l'attributo con nome [`ObjectNameAttribute`](../objectnameattribute/) non è presente nella collezione [`Attributes`](../../../aspose.gis/vectorlayer/attributes/), tutte le feature vengono inserite nell'oggetto con nome [`ObjectNameAttribute`](../objectnameattribute/). Il valore predefinito è "unnamed".

### Vedi anche

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


