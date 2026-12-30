---
title: "Gränssnitt ICircularString"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Geometries.ICircularString-gränssnitt. En multivertexkurva med cirkulär interpolering mellan punkter."
type: docs
weight: 2740
url: /sv/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

En kurva med flera hörn med cirkulär interpolering mellan punkterna.

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | Hämtar en redigerbar kopia av den här geometrin. |

## Anmärkningar

Den `CircularString` består av ett eller flera cirkulära bågsegment som är kopplade ende till annan. De första tre punkterna definierar det första segmentet. Den första punkten är startpunkten för bågen. Den andra punkten är någon mellanliggande punkt på bågen som inte är start- eller slutpunkt. Den tredje punkten är slutet av bågen. Efterföljande bågar definieras endast av sina mellanliggande och slutpunkter, eftersom startpunkten implicit definieras som föregående segments slutpunkt.

### Se även

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


