---
title: "TopoJsonOptions.ObjectNameAttribute"
second_title: "Aspose.GIS för .NET API-referens"
description: "TopoJsonOptions-egenskap. Namnet på attributet som återger namnet på objektet som innehåller ett feature"
type: docs
weight: 40
url: /sv/net/aspose.gis.formats.topojson/topojsonoptions/objectnameattribute/
---
## TopoJsonOptions.ObjectNameAttribute property

Namnet på attributet som speglar namnet på objektet som innehåller en funktion.

```csharp
public string ObjectNameAttribute { get; set; }
```

## Anmärkningar

TopoJSON kan innehålla ett godtyckligt antal namngivna objekt. Varje sådant objekt kan innehålla flera features. Se TopoJSON-specifikationen för mer detaljer om namngivna objekt. Vid läsning av TopoJSON anger denna egenskap vilket attribut som ska återge namnet på objektet som innehåller ett feature. Vid skrivning av TopoJSON anger denna egenskap vilket attribut som ska användas för att gruppera features i objekt. Standard är "topojson_object_name".

### Se även

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


