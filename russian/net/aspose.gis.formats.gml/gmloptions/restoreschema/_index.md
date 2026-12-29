---
title: "GmlOptions.RestoreSchema"
second_title: "Справочник API Aspose.GIS для .NET"
description: "GmlOptions свойство. Определяет, разрешено ли Aspose.GIS разбирать атрибуты в Gml‑файле, в котором отсутствует XML‑схема или её нельзя загрузить. Если установить в true, считыватель Aspose.GIS не требует наличия XML‑схемы. По умолчанию false."
type: docs
weight: 40
url: /ru/net/aspose.gis.formats.gml/gmloptions/restoreschema/
---
## GmlOptions.RestoreSchema property

Определяет, разрешено ли Aspose.GIS разбирать атрибуты в файле Gml, когда XML‑схема отсутствует или не может быть загружена. Если установлено `true`, чтение Aspose.GIS не требует наличия XML‑схемы. По умолчанию `false`.

```csharp
public bool RestoreSchema { get; set; }
```

## Примечания

Драйвер пытается автоматически разбирать классы объектов и их связанные свойства, сканируя файл и ищя «известные» объекты для определения структуры. Хотя такой подход склонен к ошибкам, он имеет преимущество работать с GML‑файлами даже если связанная XML‑схема утеряна или её нельзя загрузить из Интернета.

### См. также

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


