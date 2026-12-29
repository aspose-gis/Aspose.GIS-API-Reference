---
title: "Klasse MultiStreamPath"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.MultiStreamPath klasse. Deze klasse werkt met formaten die meerdere bestanden bevatten."
type: docs
weight: 3430
url: /nl/net/aspose.gis/multistreampath/
---
## MultiStreamPath class

Deze klasse werkt met formaten die meerdere bestanden bevatten.

```csharp
public class MultiStreamPath : AbstractPath, IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [MultiStreamPath](multistreampath/)(string, Dictionary&lt;string, Stream&gt;) | Maak een instantie van `MultiStreamPath`. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| override [Location](../../aspose.gis/multistreampath/location/) { get; } | Haalt een tekenreeksrepresentatie op van de locatie van deze `AbstractPath`. |
| override [Separator](../../aspose.gis/multistreampath/separator/) { get; } | Haalt een scheidingsteken op dat wordt gebruikt om directory-niveaus van de [`Location`](./location/) tekenreeks te scheiden. |
| [StreamSet](../../aspose.gis/multistreampath/streamset/) { get; } | Een set van daadwerkelijke streams die aan bestandsnamen zijn gekoppeld. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Combineert deze [`AbstractPath`](../abstractpath/) met opgegeven padcomponenten. |
| override [Delete](../../aspose.gis/multistreampath/delete/)() | Verwijdert een bestand waarnaar dit pad verwijst. |
| [Dispose](../../aspose.gis/multistreampath/dispose/)() | Vernietig het object en de inhoud. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Retourneert de extensie van dit [`AbstractPath`](../abstractpath/). |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Retourneert de bestandsnaam en extensie van dit [`AbstractPath`](../abstractpath/). |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Retourneert de bestandsnaam van dit [`AbstractPath`](../abstractpath/) zonder de extensie. |
| override [IsFile](../../aspose.gis/multistreampath/isfile/)() | Haalt een waarde op die aangeeft of dit pad naar een bestaand bestand wijst dat geopend kan worden voor lezen. |
| override [ListDirectory](../../aspose.gis/multistreampath/listdirectory/)() | Retourneert paden die zich binnen dit `AbstractPath` bevinden, als het een map is. |
| override [Open](../../aspose.gis/multistreampath/open/)(FileAccess) | Abstracteert een reeks open streaming multi‑bestandformaten als een pad voor het benaderen van gegevens. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Retourneert een nieuw [`AbstractPath`](../abstractpath/) met de bestandsextensie gewijzigd naar de opgegeven waarde. |

### Zie ook

* class [AbstractPath](../abstractpath/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


