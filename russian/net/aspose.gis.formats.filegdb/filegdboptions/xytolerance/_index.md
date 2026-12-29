---
title: "FileGdbOptions.XYTolerance"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство FileGdbOptions. Допуск привязки по X и Y"
type: docs
weight: 100
url: /ru/net/aspose.gis.formats.filegdb/filegdboptions/xytolerance/
---
## FileGdbOptions.XYTolerance property

Допуск привязки по X и Y.

```csharp
public double? XYTolerance { get; set; }
```

## Примечания

Это параметр создания и он не влияет на чтение и редактирование. Этот параметр управляет допуском привязки, используемым в расширенных функциях ArcGIS. Он не влияет на поведение Aspose.GIS, но может использоваться ArcGIS. Единица измерения параметра — единица системы пространственных ссылок. Если установлено значение `null`, используется значение по умолчанию. Значение по умолчанию зависит от системы пространственных ссылок и равно 0.000000008983153 градусов для географических систем или 0.001 метра для проекционных систем (значения преобразуются в единицы системы пространственных ссылок). Если система пространственных ссылок неизвестна, значение по умолчанию равно 0.001.

### См. также

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


