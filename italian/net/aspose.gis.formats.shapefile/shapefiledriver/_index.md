---
title: "Classe ShapefileDriver"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Formats.Shapefile.ShapefileDriver. Un driver per il formato Shapefile"
type: docs
weight: 2310
url: /it/net/aspose.gis.formats.shapefile/shapefiledriver/
---
## ShapefileDriver class

Un driver per il formato Shapefile.

```csharp
public class ShapefileDriver : FileDriver
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| override [CanCreateDatasets](../../aspose.gis.formats.shapefile/shapefiledriver/cancreatedatasets/) { get; } | Restituisce un valore che indica se questo driver può creare dataset. |
| override [CanCreateLayers](../../aspose.gis.formats.shapefile/shapefiledriver/cancreatelayers/) { get; } | Restituisce un valore che indica se questo driver può creare layer vettoriali. |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | Restituisce un valore che indica se questo driver può aprire dataset. |
| override [CanOpenLayers](../../aspose.gis.formats.shapefile/shapefiledriver/canopenlayers/) { get; } | Restituisce un valore che indica se questo driver può aprire layer vettoriali. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath) | Crea un dataset. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string) | Crea un dataset. |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath, DriverOptions) | Crea un dataset. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string, DriverOptions) | Crea un dataset. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath) | Crea il layer e lo apre per l'aggiunta. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string) | Crea il layer e lo apre per l'aggiunta. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, DriverOptions) | Crea il layer e lo apre per l'aggiunta. |
| [CreateLayer](../../aspose.gis.formats.shapefile/shapefiledriver/createlayer/#createlayer_3)(AbstractPath, ShapefileOptions) | Crea un layer e lo apre per aggiungere nuove feature. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, SpatialReferenceSystem) | Crea il layer e lo apre per l'aggiunta. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions) | Crea il layer e lo apre per l'aggiunta. |
| [CreateLayer](../../aspose.gis.formats.shapefile/shapefiledriver/createlayer/#createlayer_9)(string, ShapefileOptions) | Crea un layer e lo apre per aggiungere nuove feature. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, SpatialReferenceSystem) | Crea il layer e lo apre per l'aggiunta. |
| override [CreateLayer](../../aspose.gis.formats.shapefile/shapefiledriver/createlayer/#createlayer_2)(AbstractPath, DriverOptions, SpatialReferenceSystem) | Crea un layer e lo apre per aggiungere nuove feature. |
| [CreateLayer](../../aspose.gis.formats.shapefile/shapefiledriver/createlayer/#createlayer_4)(AbstractPath, ShapefileOptions, SpatialReferenceSystem) | Crea un layer e lo apre per aggiungere nuove feature. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions, SpatialReferenceSystem) | Crea il layer e lo apre per l'aggiunta. |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/)(AbstractPath, DriverOptions) | Apre un layer per la modifica. |
| [EditLayer](../../aspose.gis/filedriver/editlayer/)(string, DriverOptions) | Apre un layer per la modifica. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath) | Apre il dataset. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string) | Apre il dataset. |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath, DriverOptions) | Apre il dataset. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string, DriverOptions) | Apre il dataset. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(AbstractPath) | Apre il livello per la lettura. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string) | Apre il livello per la lettura. |
| override [OpenLayer](../../aspose.gis.formats.shapefile/shapefiledriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | Apre un layer per la lettura. |
| [OpenLayer](../../aspose.gis.formats.shapefile/shapefiledriver/openlayer/#openlayer_2)(AbstractPath, ShapefileOptions) | Apre un layer per la lettura. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string, DriverOptions) | Apre il livello per la lettura. |
| [OpenLayer](../../aspose.gis.formats.shapefile/shapefiledriver/openlayer/#openlayer_5)(string, ShapefileOptions) | Apre un layer per la lettura. |
| override [SupportsSpatialReferenceSystem](../../aspose.gis.formats.shapefile/shapefiledriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | Determina se il sistema di riferimento spaziale specificato è supportato dal driver. |

### Vedi anche

* class [FileDriver](../../aspose.gis/filedriver/)
* namespace [Aspose.Gis.Formats.Shapefile](../../aspose.gis.formats.shapefile/)
* assembly [Aspose.GIS](../../)


