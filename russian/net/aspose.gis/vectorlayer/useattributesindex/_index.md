---
title: "VectorLayer.UseAttributesIndex"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод VectorLayer. Загружает индекс атрибутов для ускорения фильтрации по значению атрибутов в методах фильтрации, таких как WhereGreater. Если индекс не существует, создаёт его сначала. Используйте forceRebuild для принудительного воссоздания индекса."
type: docs
weight: 200
url: /ru/net/aspose.gis/vectorlayer/useattributesindex/
---
## UseAttributesIndex(string, string, bool) {#useattributesindex_1}

Загружает индекс атрибутов, чтобы ускорить фильтрацию по значениям атрибутов в методах фильтрации, таких как [`WhereGreater`](../../featuressequence/wheregreater/). Если индекс не существует, создает его сначала. Используйте *forceRebuild* для принудительного воссоздания индекса.

```csharp
public void UseAttributesIndex(string indexPath, string attributeName, bool forceRebuild = false)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| indexPath | String | Путь к файлу индекса. |
| attributeName | String | Имя атрибута, по которому будет построен индекс. |
| forceRebuild | Булево | Определяет, следует ли воссоздавать индекс, даже если он уже существует. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Атрибут с таким именем не существует в слое. |
| IOException | Произошла ошибка ввода/вывода. |
| InvalidOperationException | Индекс для указанного атрибута уже загружен для этого слоя. |
| [GisException](../../gisexception/) | Файл существует и не является файлом индекса атрибутов, созданным Aspose.GIS. |

### См. также

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseAttributesIndex(AbstractPath, string, bool) {#useattributesindex}

Загружает индекс атрибутов, чтобы ускорить фильтрацию по значениям атрибутов в методах фильтрации, таких как [`WhereGreater`](../../featuressequence/wheregreater/). Если индекс не существует, создает его сначала. Используйте *forceRebuild* для принудительного воссоздания индекса.

```csharp
public virtual void UseAttributesIndex(AbstractPath indexPath, string attributeName, 
    bool forceRebuild = false)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| indexPath | AbstractPath | Путь к файлу индекса. |
| attributeName | String | Имя атрибута, по которому будет построен индекс. |
| forceRebuild | Булево | Определяет, следует ли воссоздавать индекс, даже если он уже существует. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Атрибут с таким именем не существует в слое. |
| IOException | Произошла ошибка ввода/вывода. |
| InvalidOperationException | Индекс для указанного атрибута уже загружен для этого слоя. |
| [GisException](../../gisexception/) | Файл существует и не является файлом индекса атрибутов, созданным Aspose.GIS. |

### См. также

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


