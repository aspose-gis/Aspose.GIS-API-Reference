---
title: "IGeometry.AsImage"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometry. Экспортировать эту геометрию в представление изображения"
type: docs
weight: 110
url: /ru/net/aspose.gis.geometries/igeometry/asimage/
---
## AsImage(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_1}

Экспортирует эту геометрию в изображение.

```csharp
public void AsImage(AbstractPath outputPath, Measurement width, Measurement height, 
    Renderer renderer, VectorSymbolizer symbolizer = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| outputPath | AbstractPath | Путь к выходному изображению. |
| width | Measurement | Ширина карты. |
| height | Measurement | Высота карты. |
| renderer | Renderer | Рендерер, который будет использоваться. |
| symbolizer | VectorSymbolizer | Символизатор для рендеринга. Если `null`, используется символизатор по умолчанию. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Любой аргумент `null`. |
| IOException | Произошла ошибка ввода/вывода. |
| [GisException](../../../aspose.gis/gisexception/) | Ошибка при обработке или чтении GIS-данных. |
| ArgumentException | Единица ширины или высоты — !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Ширина или высота отрицательна или равна нулю. |

### См. также

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(string, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_2}

Экспортирует эту геометрию в изображение.

```csharp
public void AsImage(string outputPath, Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| outputPath | String | Путь к выходному изображению. |
| width | Measurement | Ширина карты. |
| height | Measurement | Высота карты. |
| renderer | Renderer | Рендерер, который будет использоваться. |
| symbolizer | VectorSymbolizer | Символизатор для рендеринга. Если `null`, используется символизатор по умолчанию. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Любой аргумент `null`. |
| IOException | Произошла ошибка ввода/вывода. |
| [GisException](../../../aspose.gis/gisexception/) | Ошибка при обработке или чтении GIS-данных. |
| ArgumentException | Единица ширины или высоты — !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Ширина или высота отрицательна или равна нулю. |

### См. также

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage}

Экспортирует эту геометрию в изображение.

```csharp
public Stream AsImage(Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| width | Measurement | Ширина карты. |
| height | Measurement | Высота карты. |
| renderer | Renderer | Рендерер, который будет использоваться. |
| symbolizer | VectorSymbolizer | Символизатор для рендеринга. Если `null`, используется символизатор по умолчанию. |

### Возвращаемое значение

Изображение в виде потока

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Любой аргумент `null`. |
| IOException | Произошла ошибка ввода/вывода. |
| [GisException](../../../aspose.gis/gisexception/) | Ошибка при обработке или чтении GIS-данных. |
| ArgumentException | Единица ширины или высоты — !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Ширина или высота отрицательна или равна нулю. |

### См. также

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


