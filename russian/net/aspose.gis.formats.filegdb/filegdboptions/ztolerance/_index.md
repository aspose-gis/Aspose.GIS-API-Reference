---
title: "FileGdbOptions.ZTolerance"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство FileGdbOptions. Допуск привязки Z"
type: docs
weight: 110
url: /ru/net/aspose.gis.formats.filegdb/filegdboptions/ztolerance/
---
## FileGdbOptions.ZTolerance property

Допуск привязки по Z.

```csharp
public double? ZTolerance { get; set; }
```

## Примечания

Это параметр создания и он не влияет на чтение и редактирование. Этот параметр управляет допуском привязки, используемым в расширенных функциях ArcGIS. Он не влияет на поведение Aspose.GIS, но может использоваться ArcGIS. Единица измерения параметра — единица системы пространственных ссылок. Если установлено `null`, используется значение по умолчанию. Если система пространственных ссылок неизвестна или имеет менее трёх измерений, значение по умолчанию — 0.001. Если система пространственных ссылок имеет три измерения, значение по умолчанию — 0.001 метров, преобразованных в единицу третьего измерения.

### См. также

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


