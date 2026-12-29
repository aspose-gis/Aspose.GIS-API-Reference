---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FileGdbCoordinatePrecisionGrid method. Maakt een nieuwe FileGdbCoordinatePrecisionGrid aan zodat alle waarden binnen een rechthoek representabel zijn."
type: docs
weight: 20
url: /nl/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

Maakt een nieuwe `FileGdbCoordinatePrecisionGrid` aan zodat alle waarden binnen een rechthoek representabel zijn.

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| p1 | IPoint | Een hoek van de rechthoek. |
| p2 | IPoint | De tegenoverliggende hoek van de rechthoek. Moet dezelfde afmetingen hebben als *p1*. |

### Retourwaarde

De `FileGdbCoordinatePrecisionGrid` zodat alle waarden binnen een rechthoek representabel zijn. Waarden buiten de rechthoek zijn niet representabel, dus alle coördinaten die naar de FileGDB-laag worden geschreven, moeten binnen de rechthoek liggen.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | *p1* en *p2* vormen geen geldige niet-lege rechthoek: *p1* of *p2* is leeg. De 'HasZ'-vlag van *p1* is niet gelijk aan de 'HasZ'-vlag van *p2*. De 'HasM'-vlag van *p1* is niet gelijk aan de 'HasM'-vlag van *p2*. De 'X'-coördinaat van *p1* is gelijk aan de 'X'-coördinaat van *p2*. De 'Y'-coördinaat van *p1* is gelijk aan de 'Y'-coördinaat van *p2*. De 'Z'-coördinaat van *p1* is gelijk aan de 'Z'-coördinaat van *p2*. De 'M'-coördinaat van *p1* is gelijk aan de 'M'-coördinaat van *p2*. Een coördinaat is NaN of oneindig. |

### Zie ook

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


