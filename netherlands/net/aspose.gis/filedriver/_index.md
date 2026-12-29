---
title: "Klasse FileDriver"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.FileDriver klasse. Een driver voor een specifiek bestand‑gebaseerd formaat"
type: docs
weight: 1670
url: /nl/net/aspose.gis/filedriver/
---
## FileDriver class

Een driver voor een specifiek op bestand gebaseerd formaat.

```csharp
public abstract class FileDriver : Driver
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| abstract [CanCreateDatasets](../../aspose.gis/filedriver/cancreatedatasets/) { get; } | Haalt een waarde op die aangeeft of deze driver datasets kan maken. |
| abstract [CanCreateLayers](../../aspose.gis/filedriver/cancreatelayers/) { get; } | Haalt een waarde op die aangeeft of deze driver vectorlagen kan maken. |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | Haalt een waarde op die aangeeft of deze driver datasets kan openen. |
| abstract [CanOpenLayers](../../aspose.gis/filedriver/canopenlayers/) { get; } | Haalt een waarde op die aangeeft of deze driver vectorlagen kan openen. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset)(AbstractPath) | Maakt een dataset aan. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_2)(string) | Maakt een dataset aan. |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_1)(AbstractPath, DriverOptions) | Maakt een dataset aan. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_3)(string, DriverOptions) | Maakt een dataset aan. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer)(AbstractPath) | Maakt de laag aan en opent deze voor toevoegen. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_4)(string) | Maakt de laag aan en opent deze voor toevoegen. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_1)(AbstractPath, DriverOptions) | Maakt de laag aan en opent deze voor toevoegen. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_3)(AbstractPath, SpatialReferenceSystem) | Maakt de laag aan en opent deze voor toevoegen. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_5)(string, DriverOptions) | Maakt de laag aan en opent deze voor toevoegen. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_7)(string, SpatialReferenceSystem) | Maakt de laag aan en opent deze voor toevoegen. |
| abstract [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_2)(AbstractPath, DriverOptions, SpatialReferenceSystem) | Maakt de laag aan en opent deze voor toevoegen. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_6)(string, DriverOptions, SpatialReferenceSystem) | Maakt de laag aan en opent deze voor toevoegen. |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/#editlayer)(AbstractPath, DriverOptions) | Opent een laag voor bewerking. |
| [EditLayer](../../aspose.gis/filedriver/editlayer/#editlayer_1)(string, DriverOptions) | Opent een laag voor bewerking. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset)(AbstractPath) | Opent de dataset. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_2)(string) | Opent de dataset. |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_1)(AbstractPath, DriverOptions) | Opent de dataset. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_3)(string, DriverOptions) | Opent de dataset. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer)(AbstractPath) | Opent de laag voor lezen. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_2)(string) | Opent de laag voor lezen. |
| abstract [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | Opent de laag voor lezen. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_3)(string, DriverOptions) | Opent de laag voor lezen. |
| abstract [SupportsSpatialReferenceSystem](../../aspose.gis/filedriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | Bepaalt of het opgegeven ruimtelijk referentiesysteem door de driver wordt ondersteund. |

### Zie ook

* class [Driver](../driver/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


