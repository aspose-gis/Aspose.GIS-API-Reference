---
title: "Aspose.Gis.SpatialReferencing"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "De namespace Aspose.Gis.SpatialReferencing biedt klassen voor het werken met ruimtelijke referenties en coördinatenreferentiesystemen."
type: docs
weight: 750
url: /nl/net/aspose.gis.spatialreferencing/
---
`Aspose.Gis.SpatialReferencing` namespace biedt klassen voor het werken met ruimtelijke referenties (coördinatenreferentiesystemen).

## Klassen

| Klasse | Beschrijving |
| --- | --- |
| [Axis](./axis/) | Een as beschrijft één dimensie van een SRS. |
| [BursaWolfParameters](./bursawolfparameters/) | Klasse die parameters van de Bursa‑Wolf‑formule bevat om naar een ander datum te transformeren. |
| [CompoundSpatialReferenceSystem](./compoundspatialreferencesystem/) | Een samengestelde SRS verenigt twee onderliggende SRS, waarvan geen enkele samengesteld kan zijn. |
| [Ellipsoid](./ellipsoid/) | Ellipsoïde vertegenwoordigt een ellipsoïde die de aarde benadert. |
| [GeocentricSpatialReferenceSystem](./geocentricspatialreferencesystem/) | Geocentrische SRS is een 3‑dimensionaal cartesiaans SRS met oorsprong in het middelpunt van de aarde. |
| [GeocentricSpatialReferenceSystemParameters](./geocentricspatialreferencesystemparameters/) | Parameters om een geocentrische SRS te maken. Parameters hebben redelijke standaardwaarden, dus u hoeft slechts enkele ervan toe te wijzen. Als u `null` toewijst aan een parameter, wordt een standaardwaarde gebruikt. |
| [GeographicDatum](./geographicdatum/) | Geografisch datum koppelt lengte- en breedtegraad aan een specifieke plaats op aarde. |
| [GeographicSpatialReferenceSystem](./geographicspatialreferencesystem/) | Een geografische SRS is een SRS die gebaseerd is op lengte- en breedtegraad. Een geografische SRS kan tweedimensionaal of driedimensionaal zijn. Als een geografische SRS driedimensionaal is, dan is het eigenlijk een samengestelde SRS van een tweedimensionale SRS en een verticale SRS. |
| [GeographicSpatialReferenceSystemParameters](./geographicspatialreferencesystemparameters/) | Parameters om een geografische SRS te maken. Parameters hebben redelijke standaardwaarden, dus u hoeft slechts enkele ervan toe te wijzen. Als u `null` toewijst aan een parameter, wordt een standaardwaarde gebruikt. |
| [IdentifiableObject](./identifiableobject/) | Stelt een object voor dat een EPSG‑code en naam kan hebben. |
| [Identifier](./identifier/) | Stelt een identifier voor – een verwijzing naar een externe beschrijving van een object. Als u een SRS maakt vanuit WKT, [`Identifier`](../aspose.gis.spatialreferencing/identifier/) komt overeen met het sleutelwoord "AUTHORITY". |
| [LocalDatum](./localdatum/) | Geeft de methode aan die wordt gebruikt voor metingen in een lokaal ruimtelijk referentiesysteem. |
| [LocalSpatialReferenceSystem](./localspatialreferencesystem/) | Lokaal SRS gerelateerde coördinaten naar een bepaald object, niet de aarde. |
| [PrimeMeridian](./primemeridian/) | PrimeMeridian vertegenwoordigt een meridiaan waarbij de lengtegraad is gedefinieerd als 0. |
| [ProjectedSpatialReferenceSystem](./projectedspatialreferencesystem/) | Geprojecteerde SRS is het resultaat van het toepassen van een projectie op een geografische SRS. Een geprojecteerde SRS kan tweedimensionaal of driedimensionaal zijn. Als een geprojecteerde SRS driedimensionaal is, dan is het eigenlijk een samengestelde SRS van een tweedimensionale geprojecteerde SRS en een eendimensionale verticale SRS. |
| [ProjectedSpatialReferenceSystemParameters](./projectedspatialreferencesystemparameters/) | Parameters om een geprojecteerde SRS te maken. Sommige parameters hebben standaardwaarden. Sommige parameters hebben redelijke standaardwaarden, zodat u ze niet alleen hoeft toe te wijzen. Als u `null` toewijst aan die parameters, wordt een standaardwaarde gebruikt. [`ProjectionMethodName`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) en [`Base`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) hebben geen standaardwaarden – u moet een niet‑`null` waarde aan deze eigenschappen toewijzen. |
| [Projection](./projection/) | Stelt een projectiemethode voor met parameters die (lengtegraad, breedtegraad) naar (x, y) transformeert. |
| [SpatialReferenceSystem](./spatialreferencesystem/) | Het ruimtelijk referentiesysteem koppelt coördinaten aan plaatsen op de aarde. Er zijn verschillende typen SRS, zie [`Type`](../aspose.gis.spatialreferencing/spatialreferencesystem/type/). Bovendien, als het type SRS Geografisch of Geprojecteerd is, kan een SRS samengesteld of enkel zijn, zie [`IsCompound`](../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/). |
| [SpatialReferenceSystemTransformation](./spatialreferencesystemtransformation/) | De transformatie van het ruimtelijk referentiesysteem transformeert geometrieën van het bron‑ruimtelijk referentiesysteem naar het doel‑ruimtelijk referentiesysteem. |
| [TransformationException](./transformationexception/) | Transformatie-exception wordt gegooid wanneer er een fout optreedt tijdens de transformatie van een coördinaat of tijdens het maken van een transformatie. |
| [Unit](./unit/) | Stelt meeteenheid voor. |
| [VerticalDatum](./verticaldatum/) | Geeft de methode aan die wordt gebruikt voor verticale metingen. |
| [VerticalSpatialReferenceSystem](./verticalspatialreferencesystem/) | Vertical SRS is een eendimensionaal SRS dat hoogtencoördinaten beschrijft. |
## Enumeratie

| Enumeratie | Beschrijving |
| --- | --- |
| [AxisDirection](./axisdirection/) | Asrichting definieert de richting waarin de as wijst. |
| [GeocentricAxisesOrder](./geocentricaxisesorder/) | Stelt de volgorde van assen in een geocentrisch SRS voor. |
| [GeographicAxisesOrder](./geographicaxisesorder/) | Stelt de volgorde van assen in een geografisch SRS voor. |
| [ParameterType](./parametertype/) | Bepaalt het type van de parameter in [`Projection`](../aspose.gis.spatialreferencing/projection/). |
| [ProjectedAxisesOrder](./projectedaxisesorder/) | Stelt de volgorde van assen in een geografisch SRS voor. |
| [SpatialReferenceSystemType](./spatialreferencesystemtype/) | Stelt het type van een ruimtelijk referentiesysteem voor. |


