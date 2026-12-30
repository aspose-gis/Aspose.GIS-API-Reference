---
title: "Klass InMemoryDriver"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Formats.InMemory.InMemoryDriver klass. En drivrutin för arbete med data i minnet"
type: docs
weight: 2010
url: /sv/net/aspose.gis.formats.inmemory/inmemorydriver/
---
## InMemoryDriver class

En drivrutin för att arbeta med data i minnet.

```csharp
public sealed class InMemoryDriver : FileDriver
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| override [CanCreateDatasets](../../aspose.gis.formats.inmemory/inmemorydriver/cancreatedatasets/) { get; } | Hämtar ett värde som indikerar om denna drivrutin kan skapa dataset. |
| override [CanCreateLayers](../../aspose.gis.formats.inmemory/inmemorydriver/cancreatelayers/) { get; } | Hämtar ett värde som indikerar om denna drivrutin kan skapa vektorlager. |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | Hämtar ett värde som indikerar om denna drivrutin kan öppna dataset. |
| override [CanOpenLayers](../../aspose.gis.formats.inmemory/inmemorydriver/canopenlayers/) { get; } | Hämtar ett värde som indikerar om denna drivrutin kan öppna vektorlager. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath) | Skapar ett dataset. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string) | Skapar ett dataset. |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath, DriverOptions) | Skapar ett dataset. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string, DriverOptions) | Skapar ett dataset. |
| [CreateLayer](../../aspose.gis.formats.inmemory/inmemorydriver/createlayer/#createlayer)() | Skapar ett lager och öppnar det för att lägga till nya funktioner. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath) | Skapar lagret och öppnar det för tillägg. |
| [CreateLayer](../../aspose.gis.formats.inmemory/inmemorydriver/createlayer/#createlayer_5)(FeaturesSequence) | Skapar ett lager från en sekvens av funktioner och öppnar det för att lägga till nya funktioner. |
| [CreateLayer](../../aspose.gis.formats.inmemory/inmemorydriver/createlayer/#createlayer_6)(SpatialReferenceSystem) | Skapar ett lager och öppnar det för att lägga till nya funktioner. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string) | Skapar lagret och öppnar det för tillägg. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, DriverOptions) | Skapar lagret och öppnar det för tillägg. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, SpatialReferenceSystem) | Skapar lagret och öppnar det för tillägg. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions) | Skapar lagret och öppnar det för tillägg. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, SpatialReferenceSystem) | Skapar lagret och öppnar det för tillägg. |
| override [CreateLayer](../../aspose.gis.formats.inmemory/inmemorydriver/createlayer/#createlayer_3)(AbstractPath, DriverOptions, SpatialReferenceSystem) | Skapar ett lager och öppnar det för att lägga till nya funktioner. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions, SpatialReferenceSystem) | Skapar lagret och öppnar det för tillägg. |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/)(AbstractPath, DriverOptions) | Öppnar ett lager för redigering. |
| [EditLayer](../../aspose.gis/filedriver/editlayer/)(string, DriverOptions) | Öppnar ett lager för redigering. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath) | Öppnar datasetet. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string) | Öppnar datasetet. |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath, DriverOptions) | Öppnar datasetet. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string, DriverOptions) | Öppnar datasetet. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(AbstractPath) | Öppnar lagret för läsning. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string) | Öppnar lagret för läsning. |
| override [OpenLayer](../../aspose.gis.formats.inmemory/inmemorydriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | Öppnar ett lager för läsning. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string, DriverOptions) | Öppnar lagret för läsning. |
| override [SupportsSpatialReferenceSystem](../../aspose.gis.formats.inmemory/inmemorydriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | Bestämmer om det angivna rumsliga referenssystemet stöds av drivrutinen. |

### Se även

* class [FileDriver](../../aspose.gis/filedriver/)
* namespace [Aspose.Gis.Formats.InMemory](../../aspose.gis.formats.inmemory/)
* assembly [Aspose.GIS](../../)


