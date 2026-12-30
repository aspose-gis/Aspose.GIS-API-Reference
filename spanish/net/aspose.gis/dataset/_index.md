---
title: "Clase Dataset"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Dataset. Un conjunto de datos es la colección de instancias de VectorLayer"
type: docs
weight: 1430
url: /es/net/aspose.gis/dataset/
---
## Dataset class

Un conjunto de datos es la colección de instancias de [`VectorLayer`](../vectorlayer/).

```csharp
public abstract class Dataset : IDisposable
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| virtual [CanCreateLayers](../../aspose.gis/dataset/cancreatelayers/) { get; } | Obtiene un valor que indica si este conjunto de datos puede crear capas vectoriales. |
| virtual [CanRemoveLayers](../../aspose.gis/dataset/canremovelayers/) { get; } | Obtiene un valor que indica si este conjunto de datos puede eliminar capas vectoriales. |
| abstract [Driver](../../aspose.gis/dataset/driver/) { get; } | Obtiene el [`Driver`](./driver/) que instanció este conjunto de datos. |
| abstract [LayersCount](../../aspose.gis/dataset/layerscount/) { get; } | Obtiene el número de capas en este conjunto de datos. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [Create](../../aspose.gis/dataset/create/#create)(AbstractPath, FileDriver) | Crea un conjunto de datos. |
| static [Create](../../aspose.gis/dataset/create/#create_2)(string, FileDriver) | Crea un conjunto de datos. |
| static [Create](../../aspose.gis/dataset/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Crea un conjunto de datos. |
| static [Create](../../aspose.gis/dataset/create/#create_3)(string, FileDriver, DriverOptions) | Crea un conjunto de datos. |
| static [Open](../../aspose.gis/dataset/open/#open)(AbstractPath, FileDriver) | Abre el conjunto de datos. |
| static [Open](../../aspose.gis/dataset/open/#open_2)(IDbConnection, DatabaseDriver) | Abre el conjunto de datos. |
| static [Open](../../aspose.gis/dataset/open/#open_3)(string, FileDriver) | Abre el conjunto de datos. |
| static [Open](../../aspose.gis/dataset/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Abre el conjunto de datos. |
| static [Open](../../aspose.gis/dataset/open/#open_4)(string, FileDriver, DriverOptions) | Abre el conjunto de datos. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer)() | Crea una nueva capa vectorial y la abre para añadir. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_2)(SpatialReferenceSystem) | Crea una nueva capa vectorial y la abre para añadir. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_1)(DriverOptions, SpatialReferenceSystem) | Crea una nueva capa vectorial y la abre para añadir. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_4)(string, SpatialReferenceSystem) | Crea una nueva capa vectorial con el nombre especificado y la abre para añadir. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_3)(string, DriverOptions, SpatialReferenceSystem) | Crea una nueva capa vectorial con el nombre especificado y la abre para añadir. |
| [Dispose](../../aspose.gis/dataset/dispose/)() | Libera los recursos utilizados por el `Dataset`. |
| abstract [EditLayer](../../aspose.gis/dataset/editlayer/)(string, DriverOptions, SpatialReferenceSystem) | Abre la capa con el nombre especificado para edición. |
| abstract [EditLayerAt](../../aspose.gis/dataset/editlayerat/)(int, DriverOptions, SpatialReferenceSystem) | Abre la capa con el nombre especificado para edición. |
| abstract [GetLayerName](../../aspose.gis/dataset/getlayername/)(int) | Obtiene el nombre de la capa en el índice especificado. |
| virtual [HasLayerWithName](../../aspose.gis/dataset/haslayerwithname/)(string) | Comprueba si el conjunto de datos actual tiene una capa con un nombre específico. |
| abstract [OpenLayer](../../aspose.gis/dataset/openlayer/)(string, DriverOptions) | Abre la capa con el nombre especificado para lectura. |
| abstract [OpenLayerAt](../../aspose.gis/dataset/openlayerat/)(int, DriverOptions) | Abre la capa en el índice especificado para lectura. |
| virtual [RemoveLayer](../../aspose.gis/dataset/removelayer/)(string) | Elimina la capa vectorial con el nombre especificado. |
| virtual [RemoveLayerAt](../../aspose.gis/dataset/removelayerat/)(int) | Elimina la capa vectorial en el índice especificado. |
| virtual [RenameLayer](../../aspose.gis/dataset/renamelayer/)(string, string) | Renombrar capa en el conjunto de datos |

### Ver también

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


