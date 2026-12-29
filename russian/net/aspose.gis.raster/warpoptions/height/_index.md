---
title: "WarpOptions.Height"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство WarpOptions. Указывает высоту выходного растра в пикселях и столбцах. Если значение установлено в 0, высота автоматически вычисляется. Значение по умолчанию — 0."
type: docs
weight: 50
url: /ru/net/aspose.gis.raster/warpoptions/height/
---
## WarpOptions.Height property

Указывает высоту выходного растра в пикселях и столбцах. Если значение установлено в 0, высота вычисляется автоматически. Значение по умолчанию — "0".

```csharp
public int Height { get; set; }
```

## Примечания

Если высота установлена в 0, значение будет взято из исходной высоты или вычислено из [`CellHeight`](../cellheight/). Обратите внимание, что `Height` нельзя использовать вместе с [`CellHeight`](../cellheight/).

### См. также

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


