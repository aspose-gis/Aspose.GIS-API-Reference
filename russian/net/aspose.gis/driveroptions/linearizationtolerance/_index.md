---
title: "DriverOptions.LinearizationTolerance"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство DriverOptions. Допуск, используемый для линеаризации криволинейных геометрий."
type: docs
weight: 50
url: /ru/net/aspose.gis/driveroptions/linearizationtolerance/
---
## DriverOptions.LinearizationTolerance property

Допуск, используемый для линеаризации криволинейных геометрий.

```csharp
public double LinearizationTolerance { get; set; }
```

### Property Value

Допуск, передаваемый в [`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/) перед добавлением геометрий.

## Примечания

Это параметры создания — они не влияют на открытие. Если драйвер не поддерживает нелинейные геометрии, они автоматически линейзируются. Это свойство задает аргумент для метода [`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/), который используется для линейзации.

### См. также

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)


