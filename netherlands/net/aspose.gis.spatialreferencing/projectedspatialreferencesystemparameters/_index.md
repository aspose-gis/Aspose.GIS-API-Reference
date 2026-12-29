---
title: "Klasse ProjectedSpatialReferenceSystemParameters"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystemParameters class. Parameters om een projected SRS te maken. Sommige parameters hebben standaardwaarden. Sommige parameters hebben redelijke standaardwaarden, zodat u ze niet allemaal hoeft toe te wijzen. Als u null aan die parameters toewijst, wordt een standaardwaarde gebruikt. ProjectionMethodName en Base hebben geen standaardwaarden; u moet een niet‑null waarde aan deze eigenschappen toewijzen."
type: docs
weight: 4680
url: /nl/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/
---
## ProjectedSpatialReferenceSystemParameters class

Parameters om een projected SRS te maken. Sommige parameters hebben standaardwaarden. Sommige parameters hebben redelijke standaardwaarden, zodat u ze niet allemaal hoeft toe te wijzen. Als u `null` aan die parameters toewijst, wordt een standaardwaarde gebruikt. [`ProjectionMethodName`](./projectionmethodname/) en [`Base`](./base/) hebben geen standaardwaarden – u moet een niet‑`null` waarde aan deze eigenschappen toewijzen.

```csharp
public class ProjectedSpatialReferenceSystemParameters
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [ProjectedSpatialReferenceSystemParameters](projectedspatialreferencesystemparameters/)() | Maakt een nieuwe instantie. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/axisesorder/) { get; set; } | Volgorde van assen. Standaard is XY. |
| [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) { get; set; } | Basis geografisch SRS (SRS waarop de projectie wordt toegepast). U MOET deze eigenschap instellen op een niet‑`null` waarde om een geldig SRS te maken; deze eigenschap heeft geen standaardwaarde. |
| [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/linearunit/) { get; set; } | Eenheden die in dit SRS worden gebruikt. Standaard is [`Meter`](../unit/meter/). |
| [Name](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/name/) { get; set; } | Naam van het projected SRS. Standaard is "Unnamed". |
| [ProjectionMethodIdentifier](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodidentifier/) { get; set; } | Identifier van de projectiemethode. Er is geen standaardwaarde; u kunt deze parameter instellen op een niet‑`null` waarde als u een identifier aan de projectie wilt koppelen. Als u dat doet, is het aan u om te zorgen dat de identifier overeenkomt met de consistente naam van de projectiemethode (de naam van de projectiemethode verandert niet wanneer u deze eigenschap instelt). |
| [ProjectionMethodName](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) { get; set; } | Naam van de projectiemethode. Er is geen standaardwaarde en u MOET deze parameter instellen op een niet‑`null` waarde, omdat een projected SRS zonder projectienaam nutteloos is. |
| [XAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/xaxis/) { get; set; } | As die de X‑dimensie (horizontaal) beschrijft. Standaard is de as met oostelijke richting. |
| [YAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/yaxis/) { get; set; } | As die de Y‑dimensie (verticaal) beschrijft. Standaard is de as met noordelijke richting. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [AddProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/)(string, double) | Voegt een projectieparameter toe aan dit SRS. Als een parameter met die naam al is toegevoegd, wordt deze bijgewerkt. |
| [GetProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/getprojectionparameter/)(string) | Haalt de projectieparameter op met de opgegeven naam. |

### Zie ook

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


