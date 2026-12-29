---
title: "WarpOptions.CellWidth"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство WarpOptions. Указывает новую ширину растровой ячейки в целевых геопривязанных единицах. Если значение установлено в 0, CellWidth автоматически вычисляется. Значение по умолчанию — 0."
type: docs
weight: 30
url: /ru/net/aspose.gis.raster/warpoptions/cellwidth/
---
## WarpOptions.CellWidth property

Указывает новую ширину растровой ячейки (в целевых геопривязанных единицах). Если значение установлено в 0, `CellWidth` автоматически вычисляется. Значение по умолчанию — "0".

```csharp
public double CellWidth { get; set; }
```

## Примечания

Если ширина ячейки установлена в 0, значение будет взято из исходной ширины ячейки или вычислено из [`Width`](../width/). Обратите внимание, что `CellWidth` нельзя использовать вместе с [`Width`](../width/).

### См. также

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


