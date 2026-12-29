---
title: "Klasse InFileDriver"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Formats.InFile.InFileDriver klasse. Een driver voor het werken met gegevens en tijdelijk opslaan in een bestand"
type: docs
weight: 1990
url: /nl/net/aspose.gis.formats.infile/infiledriver/
---
## InFileDriver class

Een driver voor het werken met gegevens en tijdelijke opslag in een bestand.

```csharp
public sealed class InFileDriver : FileDriver
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| override [CanCreateDatasets](../../aspose.gis.formats.infile/infiledriver/cancreatedatasets/) { get; } | Haalt een waarde op die aangeeft of deze driver datasets kan maken. |
| override [CanCreateLayers](../../aspose.gis.formats.infile/infiledriver/cancreatelayers/) { get; } | Haalt een waarde op die aangeeft of deze driver vectorlagen kan maken. |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | Haalt een waarde op die aangeeft of deze driver datasets kan openen. |
| override [CanOpenLayers](../../aspose.gis.formats.infile/infiledriver/canopenlayers/) { get; } | Haalt een waarde op die aangeeft of deze driver vectorlagen kan openen. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath) | Maakt een dataset aan. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string) | Maakt een dataset aan. |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath, DriverOptions) | Maakt een dataset aan. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string, DriverOptions) | Maakt een dataset aan. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath) | Maakt de laag aan en opent deze voor toevoegen. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string) | Maakt de laag aan en opent deze voor toevoegen. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, DriverOptions) | Maakt de laag aan en opent deze voor toevoegen. |
| [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_3)(AbstractPath, InFileOptions) | Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, SpatialReferenceSystem) | Maakt de laag aan en opent deze voor toevoegen. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions) | Maakt de laag aan en opent deze voor toevoegen. |
| [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_9)(string, InFileOptions) | Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, SpatialReferenceSystem) | Maakt de laag aan en opent deze voor toevoegen. |
| override [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_2)(AbstractPath, DriverOptions, SpatialReferenceSystem) | Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten. |
| [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_4)(AbstractPath, InFileOptions, SpatialReferenceSystem) | Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions, SpatialReferenceSystem) | Maakt de laag aan en opent deze voor toevoegen. |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/)(AbstractPath, DriverOptions) | Opent een laag voor bewerking. |
| [EditLayer](../../aspose.gis/filedriver/editlayer/)(string, DriverOptions) | Opent een laag voor bewerking. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath) | Opent de dataset. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string) | Opent de dataset. |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath, DriverOptions) | Opent de dataset. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string, DriverOptions) | Opent de dataset. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(AbstractPath) | Opent de laag voor lezen. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string) | Opent de laag voor lezen. |
| override [OpenLayer](../../aspose.gis.formats.infile/infiledriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | Opent een laag voor lezen. |
| [OpenLayer](../../aspose.gis.formats.infile/infiledriver/openlayer/#openlayer_2)(AbstractPath, InFileOptions) | Opent een laag voor lezen. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string, DriverOptions) | Opent de laag voor lezen. |
| [OpenLayer](../../aspose.gis.formats.infile/infiledriver/openlayer/#openlayer_5)(string, InFileOptions) | Opent een laag voor lezen. |
| override [SupportsSpatialReferenceSystem](../../aspose.gis.formats.infile/infiledriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | Bepaalt of het opgegeven ruimtelijk referentiesysteem door de driver wordt ondersteund. |

### Zie ook

* class [FileDriver](../../aspose.gis/filedriver/)
* namespace [Aspose.Gis.Formats.InFile](../../aspose.gis.formats.infile/)
* assembly [Aspose.GIS](../../)


