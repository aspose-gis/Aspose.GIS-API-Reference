---
title: "TopoJsonOptions.DefaultObjectName"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad TopoJsonOptions. Nombre del objeto donde las características se colocan por defecto."
type: docs
weight: 20
url: /es/net/aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/
---
## TopoJsonOptions.DefaultObjectName property

Nombre del objeto donde se colocan las características por defecto.

```csharp
public string DefaultObjectName { get; set; }
```

## Observaciones

Esta es una opción de escritura - no afecta la lectura. TopoJSON puede contener cualquier número de objetos con nombre. Cada uno de esos objetos puede contener múltiples características. Para especificar en qué objeto colocar su característica, use la propiedad [`ObjectNameAttribute`](../objectnameattribute/). Si el atributo con nombre [`ObjectNameAttribute`](../objectnameattribute/) es `null` o no está establecido para alguna característica, esa característica se añade al objeto con el nombre `DefaultObjectName`. Si el atributo con nombre [`ObjectNameAttribute`](../objectnameattribute/) no está presente en la colección [`Attributes`](../../../aspose.gis/vectorlayer/attributes/), todas las características se colocan en el objeto con el nombre [`ObjectNameAttribute`](../objectnameattribute/). El valor predeterminado es "unnamed".

### Ver también

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


