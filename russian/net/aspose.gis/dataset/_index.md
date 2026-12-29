---
title: "Класс Dataset"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Dataset. Набор данных — это коллекция экземпляров VectorLayer."
type: docs
weight: 1430
url: /ru/net/aspose.gis/dataset/
---
## Dataset class

Набор данных — это коллекция экземпляров [`VectorLayer`](../vectorlayer/).

```csharp
public abstract class Dataset : IDisposable
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [CanCreateLayers](../../aspose.gis/dataset/cancreatelayers/) { get; } | Получает значение, указывающее, может ли этот набор данных создавать векторные слои. |
| virtual [CanRemoveLayers](../../aspose.gis/dataset/canremovelayers/) { get; } | Получает значение, указывающее, может ли этот набор данных удалять векторные слои. |
| abstract [Driver](../../aspose.gis/dataset/driver/) { get; } | Получает [`Driver`](./driver/), который создал этот набор данных. |
| abstract [LayersCount](../../aspose.gis/dataset/layerscount/) { get; } | Получает количество слоёв в этом наборе данных. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Create](../../aspose.gis/dataset/create/#create)(AbstractPath, FileDriver) | Создает набор данных. |
| static [Create](../../aspose.gis/dataset/create/#create_2)(string, FileDriver) | Создает набор данных. |
| static [Create](../../aspose.gis/dataset/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Создает набор данных. |
| static [Create](../../aspose.gis/dataset/create/#create_3)(string, FileDriver, DriverOptions) | Создает набор данных. |
| static [Open](../../aspose.gis/dataset/open/#open)(AbstractPath, FileDriver) | Открывает набор данных. |
| static [Open](../../aspose.gis/dataset/open/#open_2)(IDbConnection, DatabaseDriver) | Открывает набор данных. |
| static [Open](../../aspose.gis/dataset/open/#open_3)(string, FileDriver) | Открывает набор данных. |
| static [Open](../../aspose.gis/dataset/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Открывает набор данных. |
| static [Open](../../aspose.gis/dataset/open/#open_4)(string, FileDriver, DriverOptions) | Открывает набор данных. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer)() | Создаёт новый векторный слой и открывает его для добавления. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_2)(SpatialReferenceSystem) | Создаёт новый векторный слой и открывает его для добавления. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_1)(DriverOptions, SpatialReferenceSystem) | Создаёт новый векторный слой и открывает его для добавления. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_4)(string, SpatialReferenceSystem) | Создаёт новый векторный слой с указанным именем и открывает его для добавления. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_3)(string, DriverOptions, SpatialReferenceSystem) | Создаёт новый векторный слой с указанным именем и открывает его для добавления. |
| [Dispose](../../aspose.gis/dataset/dispose/)() | Освобождает ресурсы, используемые `Dataset`. |
| abstract [EditLayer](../../aspose.gis/dataset/editlayer/)(string, DriverOptions, SpatialReferenceSystem) | Открывает слой с указанным именем для редактирования. |
| abstract [EditLayerAt](../../aspose.gis/dataset/editlayerat/)(int, DriverOptions, SpatialReferenceSystem) | Открывает слой с указанным именем для редактирования. |
| abstract [GetLayerName](../../aspose.gis/dataset/getlayername/)(int) | Получает имя слоя по указанному индексу. |
| virtual [HasLayerWithName](../../aspose.gis/dataset/haslayerwithname/)(string) | Проверьте, имеет ли текущий набор данных слой с конкретным именем. |
| abstract [OpenLayer](../../aspose.gis/dataset/openlayer/)(string, DriverOptions) | Открывает слой с указанным именем для чтения. |
| abstract [OpenLayerAt](../../aspose.gis/dataset/openlayerat/)(int, DriverOptions) | Открывает слой по указанному индексу для чтения. |
| virtual [RemoveLayer](../../aspose.gis/dataset/removelayer/)(string) | Удаляет векторный слой с указанным именем. |
| virtual [RemoveLayerAt](../../aspose.gis/dataset/removelayerat/)(int) | Удаляет векторный слой по указанному индексу. |
| virtual [RenameLayer](../../aspose.gis/dataset/renamelayer/)(string, string) | Переименовать слой в наборе данных |

### См. также

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


