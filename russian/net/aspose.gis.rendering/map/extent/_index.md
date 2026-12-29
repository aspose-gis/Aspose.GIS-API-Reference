---
title: "Map.Extent"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство Map. Указывает границы карты для отрисовки. Если установить в null, область вычисляется во время отрисовки, чтобы включить все геометрии во всех слоях"
type: docs
weight: 40
url: /ru/net/aspose.gis.rendering/map/extent/
---
## Map.Extent property

Указывает границы карты для отрисовки. Если установлено `null`, область вычисляется во время отрисовки, чтобы включить все геометрии во всех слоях.

```csharp
public Extent Extent { get; set; }
```

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | [`IsValid`](../../../aspose.gis/extent/isvalid/) равно `false`.[`Width`](../../../aspose.gis/extent/width/) меньше или равно нулю.[`Height`](../../../aspose.gis/extent/height/) меньше или равно нулю.[`SpatialReferenceSystem`](../../../aspose.gis/extent/spatialreferencesystem/) равно `null`. |

## Примечания

Если система координат области не равна системе координат карты, область преобразуется в целевую систему координат во время отрисовки.

### См. также

* class [Extent](../../../aspose.gis/extent/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


