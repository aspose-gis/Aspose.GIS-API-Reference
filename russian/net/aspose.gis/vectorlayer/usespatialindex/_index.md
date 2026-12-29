---
title: "VectorLayer.UseSpatialIndex"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод VectorLayer. Загружает пространственный индекс для ускорения фильтрации по значениям атрибутов в методах фильтрации, таких как WhereIntersects и NearestTo. Если индекс не существует, сначала создаёт его. Используйте forceRebuild для принудительного воссоздания индекса."
type: docs
weight: 210
url: /ru/net/aspose.gis/vectorlayer/usespatialindex/
---
## UseSpatialIndex(string, bool) {#usespatialindex_1}

Загружает пространственный индекс для ускорения фильтрации по значениям атрибутов в методах фильтрации, таких как [`WhereIntersects`](../../featuressequence/whereintersects/) и [`NearestTo`](../nearestto/). Если индекс не существует, сначала создаёт его. Используйте *forceRebuild* для принудительного воссоздания индекса.

```csharp
public void UseSpatialIndex(string indexPath, bool forceRebuild = false)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| indexPath | String | Путь к файлу индекса. |
| forceRebuild | Булево | Определяет, следует ли воссоздавать индекс, даже если он уже существует. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| IOException | Произошла ошибка ввода/вывода. |
| InvalidOperationException | Пространственный индекс уже загружен для этого слоя. |
| [GisException](../../gisexception/) | Файл существует, но это не файл пространственного индекса, созданный Aspose.GIS. |

### См. также

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseSpatialIndex(AbstractPath, bool) {#usespatialindex}

Загружает пространственный индекс для ускорения фильтрации по значениям атрибутов в методах фильтрации, таких как [`WhereIntersects`](../../featuressequence/whereintersects/) и [`NearestTo`](../nearestto/). Если индекс не существует, сначала создаёт его. Используйте *forceRebuild* для принудительного воссоздания индекса.

```csharp
public virtual void UseSpatialIndex(AbstractPath indexPath, bool forceRebuild = false)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| indexPath | AbstractPath | Путь к файлу индекса. |
| forceRebuild | Булево | Определяет, следует ли воссоздавать индекс, даже если он уже существует. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| IOException | Произошла ошибка ввода/вывода. |
| InvalidOperationException | Пространственный индекс уже загружен для этого слоя. |
| [GisException](../../gisexception/) | Файл существует, но это не файл пространственного индекса, созданный Aspose.GIS. |

### См. также

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


