---
title: "FileGdbOptions.EnsureValidCoordinatesRange"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство FileGdbOptions. Должны ли координаты находиться в допустимом диапазоне"
type: docs
weight: 30
url: /ru/net/aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/
---
## FileGdbOptions.EnsureValidCoordinatesRange property

Определяет, должны ли координаты находиться в допустимом диапазоне.

```csharp
public bool EnsureValidCoordinatesRange { get; set; }
```

## Примечания

Это параметр создания и он не влияет на чтение и редактирование. Если установить `true`, при попытке записать координату со значениями вне допустимого диапазона будет выброшено исключение. Если установить `false`, такая координата будет записана без сообщений. Допустимый диапазон определяется [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/). Обратитесь к документации [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) для чтения о том, как определяется допустимый диапазон из сетки точности координат. По умолчанию `false`.

### См. также

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


