---
title: "Classe Dataset"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Dataset. Un dataset è la raccolta di istanze VectorLayer."
type: docs
weight: 1430
url: /it/net/aspose.gis/dataset/
---
## Dataset class

Un dataset è la raccolta di istanze [`VectorLayer`](../vectorlayer/).

```csharp
public abstract class Dataset : IDisposable
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| virtual [CanCreateLayers](../../aspose.gis/dataset/cancreatelayers/) { get; } | Restituisce un valore che indica se questo dataset può creare layer vettoriali. |
| virtual [CanRemoveLayers](../../aspose.gis/dataset/canremovelayers/) { get; } | Restituisce un valore che indica se questo dataset può rimuovere layer vettoriali. |
| abstract [Driver](../../aspose.gis/dataset/driver/) { get; } | Restituisce il [`Driver`](./driver/) che ha istanziato questo dataset. |
| abstract [LayersCount](../../aspose.gis/dataset/layerscount/) { get; } | Restituisce il numero di layer in questo dataset. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [Create](../../aspose.gis/dataset/create/#create)(AbstractPath, FileDriver) | Crea un dataset. |
| static [Create](../../aspose.gis/dataset/create/#create_2)(string, FileDriver) | Crea un dataset. |
| static [Create](../../aspose.gis/dataset/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Crea un dataset. |
| static [Create](../../aspose.gis/dataset/create/#create_3)(string, FileDriver, DriverOptions) | Crea un dataset. |
| static [Open](../../aspose.gis/dataset/open/#open)(AbstractPath, FileDriver) | Apre il dataset. |
| static [Open](../../aspose.gis/dataset/open/#open_2)(IDbConnection, DatabaseDriver) | Apre il dataset. |
| static [Open](../../aspose.gis/dataset/open/#open_3)(string, FileDriver) | Apre il dataset. |
| static [Open](../../aspose.gis/dataset/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Apre il dataset. |
| static [Open](../../aspose.gis/dataset/open/#open_4)(string, FileDriver, DriverOptions) | Apre il dataset. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer)() | Crea un nuovo layer vettoriale e lo apre per l'aggiunta. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_2)(SpatialReferenceSystem) | Crea un nuovo layer vettoriale e lo apre per l'aggiunta. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_1)(DriverOptions, SpatialReferenceSystem) | Crea un nuovo layer vettoriale e lo apre per l'aggiunta. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_4)(string, SpatialReferenceSystem) | Crea un nuovo layer vettoriale con il nome specificato e lo apre per l'aggiunta. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_3)(string, DriverOptions, SpatialReferenceSystem) | Crea un nuovo layer vettoriale con il nome specificato e lo apre per l'aggiunta. |
| [Dispose](../../aspose.gis/dataset/dispose/)() | Rilascia le risorse utilizzate dal `Dataset`. |
| abstract [EditLayer](../../aspose.gis/dataset/editlayer/)(string, DriverOptions, SpatialReferenceSystem) | Apre il layer con il nome specificato per la modifica. |
| abstract [EditLayerAt](../../aspose.gis/dataset/editlayerat/)(int, DriverOptions, SpatialReferenceSystem) | Apre il layer con il nome specificato per la modifica. |
| abstract [GetLayerName](../../aspose.gis/dataset/getlayername/)(int) | Restituisce il nome del layer all'indice specificato. |
| virtual [HasLayerWithName](../../aspose.gis/dataset/haslayerwithname/)(string) | Verifica se il dataset corrente ha un layer con nome specifico. |
| abstract [OpenLayer](../../aspose.gis/dataset/openlayer/)(string, DriverOptions) | Apre il layer con il nome specificato per la lettura. |
| abstract [OpenLayerAt](../../aspose.gis/dataset/openlayerat/)(int, DriverOptions) | Apre il layer all'indice specificato per la lettura. |
| virtual [RemoveLayer](../../aspose.gis/dataset/removelayer/)(string) | Rimuove il layer vettoriale con il nome specificato. |
| virtual [RemoveLayerAt](../../aspose.gis/dataset/removelayerat/)(int) | Rimuove il layer vettoriale all'indice specificato. |
| virtual [RenameLayer](../../aspose.gis/dataset/renamelayer/)(string, string) | Rinomina il layer nel dataset. |

### Vedi anche

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


