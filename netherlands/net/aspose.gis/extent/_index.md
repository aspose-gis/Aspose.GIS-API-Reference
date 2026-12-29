---
title: "Klasse Extent"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Extent klasse. Een tweedimensionale ruimtelijke begrenzingsbox"
type: docs
weight: 1610
url: /nl/net/aspose.gis/extent/
---
## Extent class

Een tweedimensionale ruimtelijke begrenzingsvak.

```csharp
public class Extent : IEquatable<Extent>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Extent](extent/#constructor)() | Maakt een nieuwe instantie. |
| [Extent](extent/#constructor_1)(SpatialReferenceSystem) | Maakt een nieuwe instantie. |
| [Extent](extent/#constructor_2)(double, double, double, double, SpatialReferenceSystem) | Maakt een nieuwe instantie. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Center](../../aspose.gis/extent/center/) { get; } | Middelpunt van de extent. |
| [Height](../../aspose.gis/extent/height/) { get; } | Hoogte van de extent. |
| [IsValid](../../aspose.gis/extent/isvalid/) { get; } | Bepaalt of deze `Extent` geldig is. |
| [SpatialReferenceSystem](../../aspose.gis/extent/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) geassocieerd met deze extent. Kan `null` zijn als [`SpatialReferenceSystem`](./spatialreferencesystem/) onbekend is. Gebruik [`GetTransformed`](./gettransformed/) om de extent te transformeren tussen verschillende ruimtelijke referentiesystemen. |
| [Width](../../aspose.gis/extent/width/) { get; } | Breedte van de extent. |
| [XMax](../../aspose.gis/extent/xmax/) { get; set; } | Maximumwaarde van de X-coördinaat. |
| [XMin](../../aspose.gis/extent/xmin/) { get; set; } | Minimumwaarde van de X-coördinaat. |
| [YMax](../../aspose.gis/extent/ymax/) { get; set; } | Maximumwaarde van de Y-coördinaat. |
| [YMin](../../aspose.gis/extent/ymin/) { get; set; } | Minimumwaarde van de Y-coördinaat. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Clone](../../aspose.gis/extent/clone/)() | Kloont deze instantie. |
| [Contains](../../aspose.gis/extent/contains/#contains)(Extent) | Bepaalt of deze extent het argument bevat. |
| [Contains](../../aspose.gis/extent/contains/#contains_1)(IGeometry) | Bepaalt of deze extent het argument bevat. |
| [Contains](../../aspose.gis/extent/contains/#contains_2)(double, double) | Bepaalt of deze extent een coördinaat bevat dat door de argumenten is gedefinieerd. |
| [Equals](../../aspose.gis/extent/equals/#equals)(Extent) | Geeft aan of het huidige object gelijk is aan een ander object van hetzelfde type. |
| override [Equals](../../aspose.gis/extent/equals/#equals_1)(object) | Bepaalt of het opgegeven object gelijk is aan het huidige object. |
| override [GetHashCode](../../aspose.gis/extent/gethashcode/)() | Dient als de standaard hash-functie. |
| [GetTransformed](../../aspose.gis/extent/gettransformed/)(SpatialReferenceSystem) | Retourneert een nieuwe extent in het opgegeven [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) die deze extent bevat. |
| [Grow](../../aspose.gis/extent/grow/#grow)(Extent) | Vergroot deze extent zodat het argument wordt opgenomen. |
| [Grow](../../aspose.gis/extent/grow/#grow_1)(double, double) | Vergroot deze extent zodat het opgegeven punt wordt opgenomen. |
| [GrowX](../../aspose.gis/extent/growx/)(double) | Vergroot deze extent langs de X-as zodat de opgegeven waarde wordt opgenomen. |
| [GrowY](../../aspose.gis/extent/growy/)(double) | Vergroot deze extent langs de Y-as zodat de opgegeven waarde wordt opgenomen. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects)(Extent) | Bepaalt of deze extent snijdt met het argument. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects_1)(IGeometry) | Bepaalt of deze extent snijdt met het argument. |
| [Normalize](../../aspose.gis/extent/normalize/)() | Wisselt [`XMin`](./xmin/) met [`XMax`](./xmax/) als [`Width`](./width/) negatief is en [`YMin`](./ymin/) met [`YMax`](./ymax/) als [`Height`](./height/) negatief is. |
| [ToPolygon](../../aspose.gis/extent/topolygon/)() | Converteert deze extent naar een rechthoekig polygoon dat het representeert. |
| override [ToString](../../aspose.gis/extent/tostring/)() | Retourneert een string die het huidige object vertegenwoordigt. |
| [operator ==](../../aspose.gis/extent/op_equality/) | Implementeert de '==' operator. |
| [operator !=](../../aspose.gis/extent/op_inequality/) | Implementeert de '!=' operator. |

### Zie ook

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


