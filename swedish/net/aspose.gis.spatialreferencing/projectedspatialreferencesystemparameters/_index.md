---
title: "Klass ProjectedSpatialReferenceSystemParameters"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystemParameters-klass. Parametrar för att skapa ett projicerat SRS. Vissa parametrar har standardvärden. Vissa parametrar har rimliga standardvärden så du behöver inte bara tilldela dem. Om du tilldelar null till dessa parametrar kommer ett standardvärde att användas. ProjectionMethodName och Base har inga standardvärden, du måste tilldela ett icke‑null‑värde till dessa egenskaper."
type: docs
weight: 4680
url: /sv/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/
---
## ProjectedSpatialReferenceSystemParameters class

Parametrar för att skapa ett projicerat SRS. Vissa parametrar har standardvärden. Vissa parametrar har rimliga standardvärden, så du behöver inte bara tilldela dem. Om du tilldelar `null` till dessa parametrar kommer ett standardvärde att användas. [`ProjectionMethodName`](./projectionmethodname/) och [`Base`](./base/) har inga standardvärden – du måste tilldela ett icke‑`null`‑värde till dessa egenskaper.

```csharp
public class ProjectedSpatialReferenceSystemParameters
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [ProjectedSpatialReferenceSystemParameters](projectedspatialreferencesystemparameters/)() | Skapar ny instans. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/axisesorder/) { get; set; } | Ordning av axlar. Standard är XY. |
| [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) { get; set; } | Basgeografiskt SRS (SRS som projektionen appliceras på). Du MÅSTE sätta denna egenskap till ett icke‑`null`‑värde för att skapa ett giltigt SRS, denna egenskap har inget standardvärde. |
| [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/linearunit/) { get; set; } | Enheter som ska användas i detta SRS. Standard är [`Meter`](../unit/meter/). |
| [Name](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/name/) { get; set; } | Namn på projicerat SRS. Standard är "Unnamed". |
| [ProjectionMethodIdentifier](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodidentifier/) { get; set; } | Identifierare för projektionens metod. Det finns inget standardvärde, du kan sätta denna parameter till ett icke‑`null`‑värde om du vill bifoga en identifierare till projektionen. Om du gör det är det upp till dig att säkerställa att identifieraren är konsekvent med projektionens metodnamn (metodnamnet kommer inte att ändras när du sätter denna egenskap). |
| [ProjectionMethodName](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) { get; set; } | Namn på projektionens metod. Det finns inget standardvärde och du MÅSTE sätta denna parameter till ett icke‑`null`‑värde, eftersom ett projicerat SRS utan projektionens namn är värdelöst. |
| [XAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/xaxis/) { get; set; } | Axel som beskriver X‑dimensionen (horisontell). Standard är en axel med östlig riktning. |
| [YAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/yaxis/) { get; set; } | Axel som beskriver Y‑dimensionen (vertikal). Standard är en axel med nordlig riktning. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [AddProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/)(string, double) | Lägger till en projektionparameter till detta SRS. Om en parameter med samma namn redan har lagts till – uppdatera den. |
| [GetProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/getprojectionparameter/)(string) | Hämtar projektionparameter med angivet namn. |

### Se även

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


