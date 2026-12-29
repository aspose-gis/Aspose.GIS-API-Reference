---
title: "Класс VectorLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.VectorLayer. Представляет векторный слой. Векторный слой — это набор географических объектов, хранящихся в файле"
type: docs
weight: 5050
url: /ru/net/aspose.gis/vectorlayer/
---
## VectorLayer class

Представляет векторный слой. Векторный слой — это набор географических объектов, хранящийся в файле.

```csharp
public abstract class VectorLayer : FeaturesSequence, IDisposable
```

## Свойства

| Имя | Описание |
| --- | --- |
| override [Attributes](../../aspose.gis/vectorlayer/attributes/) { get; } | Получает коллекцию пользовательских атрибутов для объектов в этом `VectorLayer`. |
| virtual [Count](../../aspose.gis/vectorlayer/count/) { get; } | Получает количество объектов в этом слое. |
| abstract [Driver](../../aspose.gis/vectorlayer/driver/) { get; } | Получает [`Driver`](./driver/), который создал этот слой. |
| abstract [GeometryType](../../aspose.gis/vectorlayer/geometrytype/) { get; } | Получает тип геометрии для слоя. |
| virtual [Item](../../aspose.gis/vectorlayer/item/) { get; } | Получает [`Feature`](../feature/) по указанному индексу. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Получает систему пространственной привязки этой последовательности объектов. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Create](../../aspose.gis/vectorlayer/create/#create)(AbstractPath, FileDriver) | Создаёт слой и открывает его для добавления новых объектов. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_4)(string, FileDriver) | Создаёт слой и открывает его для добавления новых объектов. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Создаёт слой и открывает его для добавления новых объектов. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_3)(AbstractPath, FileDriver, SpatialReferenceSystem) | Создает слой и открывает его для добавления. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_5)(string, FileDriver, DriverOptions) | Создаёт слой и открывает его для добавления новых объектов. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_7)(string, FileDriver, SpatialReferenceSystem) | Создает слой и открывает его для добавления. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_2)(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) | Создает слой и открывает его для добавления. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_6)(string, FileDriver, DriverOptions, SpatialReferenceSystem) | Создает слой и открывает его для добавления. |
| static [Open](../../aspose.gis/vectorlayer/open/#open)(AbstractPath, FileDriver) | Откройте слой для чтения. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_2)(string, FileDriver) | Откройте слой для чтения. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Откройте слой для чтения. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_3)(string, FileDriver, DriverOptions) | Откройте слой для чтения. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add)(Feature) | Добавляет новый объект в слой, если поддерживается `VectorLayer`'s [`Driver`](./driver/). |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add_1)(Feature, IFeatureStyle) | Добавляет новый объект с указанным стилем в слой, если поддерживается `VectorLayer`'s [`Driver`](./driver/). |
| [AsInMemory](../../aspose.gis/vectorlayer/asinmemory/)() | Создайте клон слоя в формате InMemory. |
| [ConstructFeature](../../aspose.gis/vectorlayer/constructfeature/)() | Создаёт (но не добавляет в слой) новый объект с атрибутами, соответствующими коллекции атрибутов этого слоя. После завершения задания данных для объекта используйте [`Add`](./add/), чтобы добавить объект в слой. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes)(FeaturesSequence) | Копирует атрибуты другого `VectorLayer` в этот. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes_1)(FeaturesSequence, IAttributesConverter) | Копирует атрибуты другого `VectorLayer` в этот. |
| [Dispose](../../aspose.gis/vectorlayer/dispose/)() | Освобождает ресурсы, используемые `VectorLayer`. |
| override [Equals](../../aspose.gis/vectorlayer/equals/)(object) | Определяет, равен ли указанный объект текущему объекту. |
| virtual [FindIndex](../../aspose.gis/vectorlayer/findindex/)(Func&lt;Feature, bool&gt;) | Поиск индекса [`Feature`](../feature/) согласно условию. |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Возвращает перечислитель, который проходит по элементам коллекции. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Получает пространственное покрытие этого слоя. |
| [Join](../../aspose.gis/vectorlayer/join/)(VectorLayer, JoinOptions) | Объединяет слой с текущим слоем. |
| [JoinByGeometry](../../aspose.gis/vectorlayer/joinbygeometry/)(VectorLayer, JoinByGeometryOptions) | Объединяет слой с текущим слоем по геометрии. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto)(IPoint) | Получает ближайший объект к указанной точке. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto_1)(double, double) | Получает ближайший объект к указанной координате. |
| virtual [RemoveAt](../../aspose.gis/vectorlayer/removeat/)(int) | Удалить [`Feature`](../feature/) по указанному индексу. |
| virtual [ReplaceAt](../../aspose.gis/vectorlayer/replaceat/)(int, Feature) | Заменить [`Feature`](../feature/) по указанному индексу. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver) | Сохраняет последовательность объектов в слой. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver) | Сохраняет последовательность объектов в слой. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver, SavingOptions) | Сохраняет последовательность объектов в слой. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver, SavingOptions) | Сохраняет последовательность объектов в слой. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Разделить объекты по типу геометрии. |
| virtual [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex)(AbstractPath, string, bool) | Загружает индекс атрибутов для ускорения фильтрации по значению атрибутов в методах фильтрации, таких как [`WhereGreater`](../featuressequence/wheregreater/). Если индекс не существует, создает его сначала. Используйте *forceRebuild* для принудительного воссоздания индекса. |
| [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex_1)(string, string, bool) | Загружает индекс атрибутов для ускорения фильтрации по значению атрибутов в методах фильтрации, таких как [`WhereGreater`](../featuressequence/wheregreater/). Если индекс не существует, создает его сначала. Используйте *forceRebuild* для принудительного воссоздания индекса. |
| virtual [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex)(AbstractPath, bool) | Загружает пространственный индекс для ускорения фильтрации по значению атрибутов в методах фильтрации, таких как [`WhereIntersects`](../featuressequence/whereintersects/) и [`NearestTo`](./nearestto/). Если индекс не существует, создает его сначала. Используйте *forceRebuild* для принудительного воссоздания индекса. |
| [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex_1)(string, bool) | Загружает пространственный индекс для ускорения фильтрации по значению атрибутов в методах фильтрации, таких как [`WhereIntersects`](../featuressequence/whereintersects/) и [`NearestTo`](./nearestto/). Если индекс не существует, создает его сначала. Используйте *forceRebuild* для принудительного воссоздания индекса. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Выбирает объекты, у которых значение атрибута равно указанному значению. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Выбирает объекты, у которых значение атрибута больше указанного значения. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Выбирает объекты, у которых значение атрибута больше или равно указанному значению. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(Extent) | Фильтрует объекты по экстенту. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(FeaturesSequence) | Фильтрует объекты на основе объединения всех геометрий в другой последовательности объектов. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(IGeometry) | Фильтрует объекты на основе указанной геометрии. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Объединение критериев выбора в один запрос с использованием linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Выбирает объекты, у которых значение атрибута не равно указанному значению. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Выбирает объекты, у которых атрибут не равен null. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Выбирает объекты, у которых атрибут равен null. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Выбирает объекты, у которых атрибут установлен. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Выбирает объекты, у которых значение атрибута меньше указанного значения. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Выбирает объекты, у которых значение атрибута меньше или равно указанному значению. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Выбирает объекты, у которых указанный атрибут не установлен. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert)(AbstractPath, FileDriver, AbstractPath, FileDriver) | Преобразовать слой в другой формат. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_2)(string, FileDriver, string, FileDriver) | Преобразовать слой в другой формат. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_1)(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) | Преобразовать слой в другой формат. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_3)(string, FileDriver, string, FileDriver, ConversionOptions) | Преобразовать слой в другой формат. |

### См. также

* class [FeaturesSequence](../featuressequence/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


