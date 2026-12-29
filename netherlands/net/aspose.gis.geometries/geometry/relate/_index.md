---
title: "Geometry.Relate"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Bepaalt of de DE9IM-intersectiematrix van deze geometrie en een opgegeven geometrie overeenkomt met het opgegeven patroon."
type: docs
weight: 300
url: /nl/net/aspose.gis.geometries/geometry/relate/
---
## Geometry.Relate method

Bepaalt of de DE-9IM-intersectiematrix van deze geometrie en een opgegeven geometrie overeenkomt met het opgegeven patroon.

```csharp
public bool Relate(IGeometry other, string intersectionPatternMatrix)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie. |
| intersectionPatternMatrix | String | Een patroon om mee te vergelijken. Dit moet een string zijn met een lengte van 9. Elk teken van de string vertegenwoordigt de verwachte dimensie van een intersectie: teken 0 - tussen de interieurs van de geometrieën. teken 1 - tussen het interieur van deze geometrie en de grens van een andere geometrie. teken 2 - tussen het interieur van deze geometrie en het exterieur van een andere geometrie. teken 3 - tussen de grens van deze geometrie en het interieur van een andere geometrie. teken 4 - tussen de grenzen van de geometrieën. teken 5 - tussen de grens van deze geometrie en het exterieur van een andere geometrie. teken 6 - tussen het exterieur van deze geometrie en het interieur van een andere geometrie. teken 7 - tussen het exterieur van deze geometrie en de grens van een andere geometrie. teken 8 - tussen de exterieurs van de geometrieën. Mogelijke waarden voor elk teken zijn: * - elke waarde;F - geen intersectie;T - enige intersectie;0 - puntintersectie (bijv. gedeeld punt);1 - lijnintersectie (bijv. gedeeld lijnsegment);2 - gebiedsintersectie (bijv. gedeeld deel van een polygoon); Bijvoorbeeld, een intersectiepatroon \"F0*******\" betekent dat er geen intersectie mag zijn tussen de interieurs van de geometrieën en dat intersectie tussen de grenzen van de geometrieën een punt moet zijn. Zie de OpenGIS Simple Features Specification voor meer details over het intersectiematrixpatroon. |

### Retourwaarde

`true` als deze intersectiematrix overeenkomt met het patroon; `false` anders.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | *other* is `null`. |
| ArgumentException | Een van de geometrieën is ongeldig op een manier waardoor de bewerking niet kan worden voltooid. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) van geometrieën is niet gelijk. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

## Opmerkingen

Deze methode bouwt een DE-9IM intersectiematrix en vergelijkt deze met het patroon. Zie de OpenGIS Simple Features Specification voor meer details over de DE-9IM intersectiematrix.

## Voorbeelden

De volgende code:

```csharp
geometry.Relate(other, "T*F**FFF*");
```

zal detecteren of geometrieën ruimtelijk gelijk zijn.

### Zie ook

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


