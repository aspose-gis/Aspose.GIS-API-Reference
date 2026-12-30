---
title: "TopoJsonOptions.DefaultObjectName"
second_title: "Aspose.GIS för .NET API-referens"
description: "TopoJsonOptions-egenskap. Namnet på objektet där features placeras som standard"
type: docs
weight: 20
url: /sv/net/aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/
---
## TopoJsonOptions.DefaultObjectName property

Namnet på objektet där funktioner placeras som standard.

```csharp
public string DefaultObjectName { get; set; }
```

## Anmärkningar

Detta är ett skrivalternativ – det påverkar inte läsning. TopoJSON kan innehålla ett godtyckligt antal namngivna objekt. Varje sådant objekt kan innehålla flera features. För att ange i vilket objekt ditt feature ska placeras, använd egenskapen [`ObjectNameAttribute`](../objectnameattribute/). Om attributet med namn [`ObjectNameAttribute`](../objectnameattribute/) är `null` eller inte satt för ett feature, läggs detta feature till i objektet med namnet `DefaultObjectName`. Om attributet med namn [`ObjectNameAttribute`](../objectnameattribute/) inte finns i samlingen [`Attributes`](../../../aspose.gis/vectorlayer/attributes/), placeras alla features i objektet med namn [`ObjectNameAttribute`](../objectnameattribute/). Standardvärdet är "unnamed".

### Se även

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


