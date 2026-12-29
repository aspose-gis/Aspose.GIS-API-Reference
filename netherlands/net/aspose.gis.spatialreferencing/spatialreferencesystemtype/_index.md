---
title: "Enum SpatialReferenceSystemType"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType enum. Vertegenwoordigt het type van ruimtelijk referentiesysteem"
type: docs
weight: 4720
url: /nl/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

Stelt het type van een ruimtelijk referentiesysteem voor.

```csharp
public enum SpatialReferenceSystemType
```

### Waarden

| Naam | Waarde | Beschrijving |
| --- | --- | --- |
| Unknown | `0` | Standaardwaarde. Kan worden geretourneerd vanuit [`Type`](../spatialreferencesystem/type/) als dit een samengestelde SRS is met een ongeldige combinatie van onderliggende SRS's. Zie [`IsCompound`](../spatialreferencesystem/iscompound/). |
| Geographic | `1` | Geografische SRS is gebaseerd op hoekige lengtegraad en hoekige breedtegraad. Geografische SRS kan worden geconverteerd naar [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) via de [`AsGeographic`](../spatialreferencesystem/asgeographic/) methode. |
| Geocentric | `2` | Geocentrische SRS is een driedimensionaal cartesiaans SRS met oorsprong in het middelpunt van de aarde. Geocentrische SRS kan worden geconverteerd naar [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) via de [`AsGeocentric`](../spatialreferencesystem/asgeocentric/) methode. |
| Projected | `3` | Geprojecteerde SRS is gebaseerd op lineaire X en lineaire Y. Het is het resultaat van het toepassen van een projectie op een geografische SRS. Geprojecteerde SRS kan worden geconverteerd naar [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) via de [`AsProjected`](../spatialreferencesystem/asprojected/) methode. |
| Vertical | `4` | Verticale SRS beschrijft een lineaire hoogtacoördinaat. Verticale SRS kan worden geconverteerd naar [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) via de [`AsVertical`](../spatialreferencesystem/asvertical/) methode. |
| Local | `5` | Lokale SRS relateert coördinaten aan een bepaald object, anders dan de aarde. Lokale SRS kan worden geconverteerd naar [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) via de [`AsLocal`](../spatialreferencesystem/aslocal/) methode. |

### Zie ook

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


