---
title: "Classe FileDriver"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.FileDriver. Un driver per un formato basato su file specifico"
type: docs
weight: 1670
url: /it/net/aspose.gis/filedriver/
---
## FileDriver class

Un driver per un formato basato su file specifico.

```csharp
public abstract class FileDriver : Driver
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| abstract [CanCreateDatasets](../../aspose.gis/filedriver/cancreatedatasets/) { get; } | Restituisce un valore che indica se questo driver può creare dataset. |
| abstract [CanCreateLayers](../../aspose.gis/filedriver/cancreatelayers/) { get; } | Restituisce un valore che indica se questo driver può creare layer vettoriali. |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | Restituisce un valore che indica se questo driver può aprire dataset. |
| abstract [CanOpenLayers](../../aspose.gis/filedriver/canopenlayers/) { get; } | Restituisce un valore che indica se questo driver può aprire layer vettoriali. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset)(AbstractPath) | Crea un dataset. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_2)(string) | Crea un dataset. |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_1)(AbstractPath, DriverOptions) | Crea un dataset. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_3)(string, DriverOptions) | Crea un dataset. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer)(AbstractPath) | Crea il layer e lo apre per l'aggiunta. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_4)(string) | Crea il layer e lo apre per l'aggiunta. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_1)(AbstractPath, DriverOptions) | Crea il layer e lo apre per l'aggiunta. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_3)(AbstractPath, SpatialReferenceSystem) | Crea il layer e lo apre per l'aggiunta. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_5)(string, DriverOptions) | Crea il layer e lo apre per l'aggiunta. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_7)(string, SpatialReferenceSystem) | Crea il layer e lo apre per l'aggiunta. |
| abstract [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_2)(AbstractPath, DriverOptions, SpatialReferenceSystem) | Crea il layer e lo apre per l'aggiunta. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_6)(string, DriverOptions, SpatialReferenceSystem) | Crea il layer e lo apre per l'aggiunta. |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/#editlayer)(AbstractPath, DriverOptions) | Apre un layer per la modifica. |
| [EditLayer](../../aspose.gis/filedriver/editlayer/#editlayer_1)(string, DriverOptions) | Apre un layer per la modifica. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset)(AbstractPath) | Apre il dataset. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_2)(string) | Apre il dataset. |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_1)(AbstractPath, DriverOptions) | Apre il dataset. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_3)(string, DriverOptions) | Apre il dataset. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer)(AbstractPath) | Apre il livello per la lettura. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_2)(string) | Apre il livello per la lettura. |
| abstract [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | Apre il livello per la lettura. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_3)(string, DriverOptions) | Apre il livello per la lettura. |
| abstract [SupportsSpatialReferenceSystem](../../aspose.gis/filedriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | Determina se il sistema di riferimento spaziale specificato è supportato dal driver. |

### Vedi anche

* class [Driver](../driver/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


