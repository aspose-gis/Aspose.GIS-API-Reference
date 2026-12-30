---
title: "Klass Extent"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Extent‑klass. En tvådimensionell rumslig avgränsningslåda"
type: docs
weight: 1610
url: /sv/net/aspose.gis/extent/
---
## Extent class

En tvådimensionell rumslig avgränsningsruta.

```csharp
public class Extent : IEquatable<Extent>
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Extent](extent/#constructor)() | Skapar ny instans. |
| [Extent](extent/#constructor_1)(SpatialReferenceSystem) | Skapar ny instans. |
| [Extent](extent/#constructor_2)(double, double, double, double, SpatialReferenceSystem) | Skapar ny instans. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Center](../../aspose.gis/extent/center/) { get; } | Centrum för avgränsningen. |
| [Height](../../aspose.gis/extent/height/) { get; } | Höjd på avgränsningen. |
| [IsValid](../../aspose.gis/extent/isvalid/) { get; } | Bestämmer om denna `Extent` är giltig. |
| [SpatialReferenceSystem](../../aspose.gis/extent/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) associerad med denna avgränsning. Kan vara `null` om [`SpatialReferenceSystem`](./spatialreferencesystem/) är okänt. Använd [`GetTransformed`](./gettransformed/) för att transformera avgränsningen mellan olika rumsliga referenssystem. |
| [Width](../../aspose.gis/extent/width/) { get; } | Bredd på utbredningen. |
| [XMax](../../aspose.gis/extent/xmax/) { get; set; } | Maximalt värde för X-koordinaten. |
| [XMin](../../aspose.gis/extent/xmin/) { get; set; } | Minimalt värde för X-koordinaten. |
| [YMax](../../aspose.gis/extent/ymax/) { get; set; } | Maximalt värde för Y-koordinaten. |
| [YMin](../../aspose.gis/extent/ymin/) { get; set; } | Minimalt värde för Y-koordinaten. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../aspose.gis/extent/clone/)() | Klonar detta objekt. |
| [Contains](../../aspose.gis/extent/contains/#contains)(Extent) | Bestämmer om denna utbredning innehåller argumentet. |
| [Contains](../../aspose.gis/extent/contains/#contains_1)(IGeometry) | Bestämmer om denna utbredning innehåller argumentet. |
| [Contains](../../aspose.gis/extent/contains/#contains_2)(double, double) | Bestämmer om denna utbredning innehåller en koordinat som definieras av argumenten. |
| [Equals](../../aspose.gis/extent/equals/#equals)(Extent) | Indikerar om det aktuella objektet är lika med ett annat objekt av samma typ. |
| override [Equals](../../aspose.gis/extent/equals/#equals_1)(object) | Bestämmer om det angivna objektet är lika med det aktuella objektet. |
| override [GetHashCode](../../aspose.gis/extent/gethashcode/)() | Fungerar som standardhashfunktion. |
| [GetTransformed](../../aspose.gis/extent/gettransformed/)(SpatialReferenceSystem) | Returnerar en ny utbredning i angivet [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) som innehåller denna utbredning. |
| [Grow](../../aspose.gis/extent/grow/#grow)(Extent) | Utökar denna utbredning så att den inkluderar argumentet. |
| [Grow](../../aspose.gis/extent/grow/#grow_1)(double, double) | Utökar denna utbredning så att den inkluderar den angivna punkten. |
| [GrowX](../../aspose.gis/extent/growx/)(double) | Utökar denna utbredning längs X-axeln så att den inkluderar det angivna värdet. |
| [GrowY](../../aspose.gis/extent/growy/)(double) | Utökar denna utbredning längs Y-axeln så att den inkluderar det angivna värdet. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects)(Extent) | Bestämmer om denna utbredning skär med argumentet. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects_1)(IGeometry) | Bestämmer om denna utbredning skär med argumentet. |
| [Normalize](../../aspose.gis/extent/normalize/)() | Byter [`XMin`](./xmin/) mot [`XMax`](./xmax/) om [`Width`](./width/) är negativ och [`YMin`](./ymin/) mot [`YMax`](./ymax/) om [`Height`](./height/) är negativ. |
| [ToPolygon](../../aspose.gis/extent/topolygon/)() | Konverterar denna utbredning till en rektangulär polygon som representerar den. |
| override [ToString](../../aspose.gis/extent/tostring/)() | Returnerar en sträng som representerar det aktuella objektet. |
| [operator ==](../../aspose.gis/extent/op_equality/) | Implementerar operatorn '=='. |
| [operator !=](../../aspose.gis/extent/op_inequality/) | Implementerar operatorn '!='. |

### Se även

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


