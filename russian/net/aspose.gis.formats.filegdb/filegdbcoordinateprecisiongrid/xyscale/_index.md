---
title: "FileGdbCoordinatePrecisionGrid.XYScale"
second_title: "Справочник API Aspose.GIS для .NET"
description: "FileGdbCoordinatePrecisionGrid свойство. Получает или задает масштаб координат X и Y. Если установлено в null, используется значение по умолчанию."
type: docs
weight: 60
url: /ru/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/
---
## FileGdbCoordinatePrecisionGrid.XYScale property

Получает или задает масштаб координат X и Y. Если установить `null`, используется значение по умолчанию.

```csharp
public double? XYScale { get; set; }
```

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Аргумент не является положительным. |

## Примечания

Значение по умолчанию: `1e9` для [`VectorLayer`](../../../aspose.gis/vectorlayer/) с географической [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) и `XYScale = 1 / XYTolerance * 10` для [`VectorLayer`](../../../aspose.gis/vectorlayer/) с проецируемой [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/).

### См. также

* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


