---
title: "TopoJsonOptions.DefaultObjectName"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "TopoJsonOptions eigenschap. Naam van het object waarin features standaard worden geplaatst"
type: docs
weight: 20
url: /nl/net/aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/
---
## TopoJsonOptions.DefaultObjectName property

Naam van het object waarin features standaard worden geplaatst.

```csharp
public string DefaultObjectName { get; set; }
```

## Opmerkingen

Dit is een schrijfoptie - het heeft geen invloed op het lezen. TopoJSON kan een willekeurig aantal benoemde objecten bevatten. Elk dergelijk object kan meerdere features bevatten. Om op te geven in welk object je feature moet worden geplaatst, gebruik je de eigenschap [`ObjectNameAttribute`](../objectnameattribute/). Als het attribuut met de naam [`ObjectNameAttribute`](../objectnameattribute/) `null` is of niet is ingesteld voor een feature, wordt deze feature toegevoegd aan het object met de naam `DefaultObjectName`. Als het attribuut met de naam [`ObjectNameAttribute`](../objectnameattribute/) niet aanwezig is in de collectie [`Attributes`](../../../aspose.gis/vectorlayer/attributes/), worden alle features geplaatst in het object met de naam [`ObjectNameAttribute`](../objectnameattribute/). Standaardwaarde is "unnamed".

### Zie ook

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


