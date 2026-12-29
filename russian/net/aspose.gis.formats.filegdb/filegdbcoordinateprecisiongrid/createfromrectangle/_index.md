---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "Справочник API Aspose.GIS для .NET"
description: "FileGdbCoordinatePrecisionGrid метод. Создаёт новый FileGdbCoordinatePrecisionGrid так, чтобы все значения внутри прямоугольника были представимы"
type: docs
weight: 20
url: /ru/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

Создает новый `FileGdbCoordinatePrecisionGrid`, так чтобы все значения внутри прямоугольника были представимы.

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| p1 | IPoint | Один угол прямоугольника. |
| p2 | IPoint | Противоположный угол прямоугольника. Должен иметь те же размеры, что и *p1*. |

### Возвращаемое значение

Этот `FileGdbCoordinatePrecisionGrid` так, чтобы все значения внутри прямоугольника были представимы. Значения за пределами прямоугольника не представимы, поэтому все координаты, которые будут записаны в слой FileGDB, должны находиться внутри прямоугольника.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | *p1* и *p2* не образуют корректный непустой прямоугольник: *p1* или *p2* пусты. Флаг 'HasZ' у *p1* не равен флагу 'HasZ' у *p2*. Флаг 'HasM' у *p1* не равен флагу 'HasM' у *p2*. Координата 'X' у *p1* равна координате 'X' у *p2*. Координата 'Y' у *p1* равна координате 'Y' у *p2*. Координата 'Z' у *p1* равна координате 'Z' у *p2*. Координата 'M' у *p1* равна координате 'M' у *p2*. Любая координата является NaN или бесконечностью. |

### См. также

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


