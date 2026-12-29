---
title: "Klasse Dataset"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Dataset klasse. Een dataset is de verzameling van VectorLayer‑instanties"
type: docs
weight: 1430
url: /nl/net/aspose.gis/dataset/
---
## Dataset class

Een dataset is de verzameling van [`VectorLayer`](../vectorlayer/) instanties.

```csharp
public abstract class Dataset : IDisposable
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| virtual [CanCreateLayers](../../aspose.gis/dataset/cancreatelayers/) { get; } | Haalt een waarde op die aangeeft of deze dataset vectorlagen kan maken. |
| virtual [CanRemoveLayers](../../aspose.gis/dataset/canremovelayers/) { get; } | Haalt een waarde op die aangeeft of deze dataset vectorlagen kan verwijderen. |
| abstract [Driver](../../aspose.gis/dataset/driver/) { get; } | Haalt de [`Driver`](./driver/) op die deze dataset heeft geïnstantieerd. |
| abstract [LayersCount](../../aspose.gis/dataset/layerscount/) { get; } | Haalt het aantal lagen in deze dataset op. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [Create](../../aspose.gis/dataset/create/#create)(AbstractPath, FileDriver) | Maakt een dataset aan. |
| static [Create](../../aspose.gis/dataset/create/#create_2)(string, FileDriver) | Maakt een dataset aan. |
| static [Create](../../aspose.gis/dataset/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Maakt een dataset aan. |
| static [Create](../../aspose.gis/dataset/create/#create_3)(string, FileDriver, DriverOptions) | Maakt een dataset aan. |
| static [Open](../../aspose.gis/dataset/open/#open)(AbstractPath, FileDriver) | Opent de dataset. |
| static [Open](../../aspose.gis/dataset/open/#open_2)(IDbConnection, DatabaseDriver) | Opent de dataset. |
| static [Open](../../aspose.gis/dataset/open/#open_3)(string, FileDriver) | Opent de dataset. |
| static [Open](../../aspose.gis/dataset/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Opent de dataset. |
| static [Open](../../aspose.gis/dataset/open/#open_4)(string, FileDriver, DriverOptions) | Opent de dataset. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer)() | Maakt een nieuwe vectorlaag aan en opent deze voor toevoegen. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_2)(SpatialReferenceSystem) | Maakt een nieuwe vectorlaag aan en opent deze voor toevoegen. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_1)(DriverOptions, SpatialReferenceSystem) | Maakt een nieuwe vectorlaag aan en opent deze voor toevoegen. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_4)(string, SpatialReferenceSystem) | Maakt een nieuwe vectorlaag met opgegeven naam aan en opent deze voor toevoegen. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_3)(string, DriverOptions, SpatialReferenceSystem) | Maakt een nieuwe vectorlaag met opgegeven naam aan en opent deze voor toevoegen. |
| [Dispose](../../aspose.gis/dataset/dispose/)() | Vrijgeeft de bronnen die door de `Dataset` worden gebruikt. |
| abstract [EditLayer](../../aspose.gis/dataset/editlayer/)(string, DriverOptions, SpatialReferenceSystem) | Opent de laag met opgegeven naam voor bewerken. |
| abstract [EditLayerAt](../../aspose.gis/dataset/editlayerat/)(int, DriverOptions, SpatialReferenceSystem) | Opent de laag met opgegeven naam voor bewerken. |
| abstract [GetLayerName](../../aspose.gis/dataset/getlayername/)(int) | Haalt de naam op van de laag op de opgegeven index. |
| virtual [HasLayerWithName](../../aspose.gis/dataset/haslayerwithname/)(string) | Controleer of de huidige dataset een laag heeft met een specifieke naam. |
| abstract [OpenLayer](../../aspose.gis/dataset/openlayer/)(string, DriverOptions) | Opent de laag met opgegeven naam voor lezen. |
| abstract [OpenLayerAt](../../aspose.gis/dataset/openlayerat/)(int, DriverOptions) | Opent de laag op de opgegeven index voor lezen. |
| virtual [RemoveLayer](../../aspose.gis/dataset/removelayer/)(string) | Verwijdert de vectorlaag met opgegeven naam. |
| virtual [RemoveLayerAt](../../aspose.gis/dataset/removelayerat/)(int) | Verwijdert de vectorlaag op de opgegeven index. |
| virtual [RenameLayer](../../aspose.gis/dataset/renamelayer/)(string, string) | Hernoem laag in dataset |

### Zie ook

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


