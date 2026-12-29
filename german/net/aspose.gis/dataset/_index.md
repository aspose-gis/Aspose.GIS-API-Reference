---
title: "Klasse Dataset"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Dataset‑Klasse. Ein Datensatz ist die Sammlung von VectorLayer‑Instanzen"
type: docs
weight: 1430
url: /de/net/aspose.gis/dataset/
---
## Dataset class

Ein Datensatz ist die Sammlung von [`VectorLayer`](../vectorlayer/)‑Instanzen.

```csharp
public abstract class Dataset : IDisposable
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| virtual [CanCreateLayers](../../aspose.gis/dataset/cancreatelayers/) { get; } | Ermittelt einen Wert, der angibt, ob dieser Datensatz Vektorlayer erstellen kann. |
| virtual [CanRemoveLayers](../../aspose.gis/dataset/canremovelayers/) { get; } | Ermittelt einen Wert, der angibt, ob dieser Datensatz Vektorlayer entfernen kann. |
| abstract [Driver](../../aspose.gis/dataset/driver/) { get; } | Ermittelt den [`Driver`](./driver/), der diesen Datensatz erstellt hat. |
| abstract [LayersCount](../../aspose.gis/dataset/layerscount/) { get; } | Ermittelt die Anzahl der Layer in diesem Datensatz. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [Create](../../aspose.gis/dataset/create/#create)(AbstractPath, FileDriver) | Erstellt einen Datensatz. |
| static [Create](../../aspose.gis/dataset/create/#create_2)(string, FileDriver) | Erstellt einen Datensatz. |
| static [Create](../../aspose.gis/dataset/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Erstellt einen Datensatz. |
| static [Create](../../aspose.gis/dataset/create/#create_3)(string, FileDriver, DriverOptions) | Erstellt einen Datensatz. |
| static [Open](../../aspose.gis/dataset/open/#open)(AbstractPath, FileDriver) | Öffnet den Datensatz. |
| static [Open](../../aspose.gis/dataset/open/#open_2)(IDbConnection, DatabaseDriver) | Öffnet den Datensatz. |
| static [Open](../../aspose.gis/dataset/open/#open_3)(string, FileDriver) | Öffnet den Datensatz. |
| static [Open](../../aspose.gis/dataset/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Öffnet den Datensatz. |
| static [Open](../../aspose.gis/dataset/open/#open_4)(string, FileDriver, DriverOptions) | Öffnet den Datensatz. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer)() | Erstellt einen neuen Vektorlayer und öffnet ihn zum Anhängen. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_2)(SpatialReferenceSystem) | Erstellt einen neuen Vektorlayer und öffnet ihn zum Anhängen. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_1)(DriverOptions, SpatialReferenceSystem) | Erstellt einen neuen Vektorlayer und öffnet ihn zum Anhängen. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_4)(string, SpatialReferenceSystem) | Erstellt einen neuen Vektorlayer mit dem angegebenen Namen und öffnet ihn zum Anhängen. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_3)(string, DriverOptions, SpatialReferenceSystem) | Erstellt einen neuen Vektorlayer mit dem angegebenen Namen und öffnet ihn zum Anhängen. |
| [Dispose](../../aspose.gis/dataset/dispose/)() | Gibt die vom `Dataset` verwendeten Ressourcen frei. |
| abstract [EditLayer](../../aspose.gis/dataset/editlayer/)(string, DriverOptions, SpatialReferenceSystem) | Öffnet den Layer mit dem angegebenen Namen zum Bearbeiten. |
| abstract [EditLayerAt](../../aspose.gis/dataset/editlayerat/)(int, DriverOptions, SpatialReferenceSystem) | Öffnet den Layer mit dem angegebenen Namen zum Bearbeiten. |
| abstract [GetLayerName](../../aspose.gis/dataset/getlayername/)(int) | Ermittelt den Namen des Layers am angegebenen Index. |
| virtual [HasLayerWithName](../../aspose.gis/dataset/haslayerwithname/)(string) | Überprüft, ob der aktuelle Datensatz einen Layer mit einem bestimmten Namen hat |
| abstract [OpenLayer](../../aspose.gis/dataset/openlayer/)(string, DriverOptions) | Öffnet den Layer mit dem angegebenen Namen zum Lesen. |
| abstract [OpenLayerAt](../../aspose.gis/dataset/openlayerat/)(int, DriverOptions) | Öffnet den Layer am angegebenen Index zum Lesen. |
| virtual [RemoveLayer](../../aspose.gis/dataset/removelayer/)(string) | Entfernt den Vektorlayer mit dem angegebenen Namen. |
| virtual [RemoveLayerAt](../../aspose.gis/dataset/removelayerat/)(int) | Entfernt die Vektorebene am angegebenen Index. |
| virtual [RenameLayer](../../aspose.gis/dataset/renamelayer/)(string, string) | Ebene im Datensatz umbenennen |

### Siehe auch

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


