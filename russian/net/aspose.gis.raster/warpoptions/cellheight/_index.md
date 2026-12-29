---
title: "WarpOptions.CellHeight"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство WarpOptions. Указывает новую высоту растровой ячейки в целевых геопривязанных единицах. Если значение установлено в 0, CellHeight автоматически вычисляется. Значение по умолчанию — 0."
type: docs
weight: 20
url: /ru/net/aspose.gis.raster/warpoptions/cellheight/
---
## WarpOptions.CellHeight property

Указывает новую высоту растровой ячейки (в целевых геопривязанных единицах). Если значение установлено в 0, `CellHeight` автоматически вычисляется. Значение по умолчанию — "0".

```csharp
public double CellHeight { get; set; }
```

## Примечания

Если высота установлена в 0, значение будет взято из исходной высоты ячейки или вычислено из [`Height`](../height/). Обратите внимание, что `CellHeight` нельзя использовать вместе с [`Height`](../height/).

### См. также

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


