---
title: "Klasse AbstractPath"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.AbstractPath klasse. Een AbstractPath is een basisklasse voor klassen die een unieke locatie specificeren in een omgeving die lijkt op een bestandssysteem, zoals een lokaal bestandssysteem, een externe bestandsopslag of een ZIP-archief, onder andere."
type: docs
weight: 10
url: /nl/net/aspose.gis/abstractpath/
---
## AbstractPath class

Een `AbstractPath` is een basisklasse voor klassen die een unieke locatie specificeren in een omgeving die lijkt op een bestandssysteem, zoals een lokaal bestandssysteem, een externe bestandsopslag of een ZIP‑archief, onder andere.

```csharp
public abstract class AbstractPath
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| abstract [Location](../../aspose.gis/abstractpath/location/) { get; } | Haalt een tekenreeksrepresentatie op van de locatie van deze `AbstractPath`. |
| abstract [Separator](../../aspose.gis/abstractpath/separator/) { get; } | Haalt een scheidingsteken op dat wordt gebruikt om directory-niveaus van de [`Location`](./location/) tekenreeks te scheiden. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [FromLocalPath](../../aspose.gis/abstractpath/fromlocalpath/)(string) | Maakt een `AbstractPath` aan die een locatie op het lokale bestandssysteem vertegenwoordigt. |
| static [FromStream](../../aspose.gis/abstractpath/fromstream/)(Stream) | Maakt een `AbstractPath` aan vanuit een Stream. |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Combineert deze `AbstractPath` met opgegeven padcomponenten. |
| abstract [Delete](../../aspose.gis/abstractpath/delete/)() | Verwijdert een bestand waarnaar dit pad verwijst. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Retourneert de extensie van deze `AbstractPath`. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Retourneert de bestandsnaam en extensie van deze `AbstractPath`. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Retourneert de bestandsnaam van deze `AbstractPath` zonder de extensie. |
| abstract [IsFile](../../aspose.gis/abstractpath/isfile/)() | Haalt een waarde op die aangeeft of dit pad naar een bestaand bestand wijst dat geopend kan worden voor lezen. |
| abstract [ListDirectory](../../aspose.gis/abstractpath/listdirectory/)() | Retourneert paden die zich binnen dit `AbstractPath` bevinden, als het een map is. |
| abstract [Open](../../aspose.gis/abstractpath/open/)(FileAccess) | Opent deze `AbstractPath` als een bestand. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Retourneert een nieuwe `AbstractPath` met de bestandsextensie gewijzigd naar de opgegeven waarde. |

## Opmerkingen

Een `AbstractPath` kan een locatie op een lokaal bestandssysteem, een locatie op een extern bestandssysteem of een externe opslag zoals Azure Blob Storage specificeren, enzovoort. De locatie kan wijzen naar bestaande of niet-bestaande bestand-achtige objecten, map-achtige objecten, of een andere betekenis hebben die logisch is voor de omgeving waartoe het behoort. Bijvoorbeeld, een `AbstractPath`-afgeleide die een locatie op het lokale bestandssysteem vertegenwoordigt, kan wijzen naar een bestaand bestand, een map, of naar een plek in het bestandssysteem die nog niet is aangemaakt. Om een nieuwe bestandssysteem-achtige opslag beschikbaar te maken voor `Aspose.GIS`, moet men deze klasse overerven en de abstracte methoden implementeren.

### Zie ook

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


