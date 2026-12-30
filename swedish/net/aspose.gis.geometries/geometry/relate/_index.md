---
title: "Geometry.Relate"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry-metod. Avgör om DE9IM-intersectionsmatrisen för denna geometri och en specificerad geometri matchar det angivna mönstret."
type: docs
weight: 300
url: /sv/net/aspose.gis.geometries/geometry/relate/
---
## Geometry.Relate method

Bestämmer om DE-9IM-skärningsmatrisen för den här geometrin och en angiven geometri matchar det angivna mönstret.

```csharp
public bool Relate(IGeometry other, string intersectionPatternMatrix)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri. |
| intersectionPatternMatrix | String | Ett mönster att matcha med. Detta bör vara en sträng med längd lika med 9. Varje tecken i strängen representerar förväntad dimension av en korsning: tecken 0 - mellan interiörer av geometrierna. tecken 1 - mellan interiören av denna geometri och gränsen av en annan geometri. tecken 2 - mellan interiören av denna geometri och exteriören av en annan geometri. tecken 3 - mellan gränsen av denna geometri och interiören av en annan geometri. tecken 4 - mellan gränserna av geometrierna. tecken 5 - mellan gränsen av denna geometri och exteriören av en annan geometri. tecken 6 - mellan exteriören av denna geometri och interiören av en annan geometri. tecken 7 - mellan exteriören av denna geometri och gränsen av en annan geometri. tecken 8 - mellan exteriörerna av geometrierna. Möjliga värden för varje tecken är: * - vilket värde som helst;F - ingen korsning;T - någon korsning;0 - punktkorsning (t.ex. delad punkt);1 - linjekorsning (t.ex. delat linjesegment);2 - områdeskorsning (t.ex. delad del av polygon); Till exempel betyder ett korsningsmönster \"F0*******\" att det inte ska finnas någon korsning mellan geometriernas interiörer och korsningen mellan geometriernas gränser måste vara en punkt. Se OpenGIS Simple Features Specification för mer detaljer om korsningsmatrisens mönster. |

### Returvärde

`true` om denna korsningsmatris matchar mönstret; `false` annars.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | *other* är `null`. |
| ArgumentException | En av geometrierna är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

## Anmärkningar

Denna metod bygger DE-9IM korsningsmatris och matchar den med mönstret. Se OpenGIS Simple Features Specification för mer detaljer om DE-9IM korsningsmatris.

## Exempel

Följande kod:

```csharp
geometry.Relate(other, "T*F**FFF*");
```

kommer att upptäcka om geometrier är rumsligt lika.

### Se även

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


