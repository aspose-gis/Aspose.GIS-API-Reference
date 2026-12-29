---
title: "Interface ICircularString"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Geometries.ICircularString interface. Een multivertexcurve met cirkelinterpolatie tussen punten"
type: docs
weight: 2740
url: /nl/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

Een curve met meerdere hoekpunten en cirkelinterpolatie tussen punten.

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | Haalt een bewerkbare kopie van deze geometrie op. |

## Opmerkingen

De `CircularString` bestaat uit één of meer cirkelboogsegmenten die van het ene uiteinde naar het andere zijn verbonden. De eerste drie punten definiëren het eerste segment. Het eerste punt is het startpunt van de boog. Het tweede punt is een willekeurig tussenliggend punt op de boog, anders dan het start- of eindpunt. Het derde punt is het eindpunt van de boog. Volgende bogen worden alleen gedefinieerd door hun tussenliggende en eindpunten, aangezien het startpunt impliciet wordt gedefinieerd als het eindpunt van het vorige segment.

### Zie ook

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


