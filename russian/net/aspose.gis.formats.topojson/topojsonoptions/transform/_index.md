---
title: "TopoJsonOptions.Transform"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство TopoJsonOptions. Указывает объект трансформации, используемый для квантования координат и дельта‑кодирования дуг в результирующем TopoJSON."
type: docs
weight: 60
url: /ru/net/aspose.gis.formats.topojson/topojsonoptions/transform/
---
## TopoJsonOptions.Transform property

Указывает объект трансформации, используемый для квантизации координат и дельта‑кодирования дуг в выходном TopoJSON.

```csharp
public TopoJsonTransform Transform { get; set; }
```

## Примечания

Это параметр записи — он не влияет на чтение. Этот параметр взаимно исключает [`QuantizationNumber`](../quantizationnumber/) — только один из этих двух параметров может быть не `null`. Если он не `null`, координаты выходного TopoJSON квантируются, а дуги дельта‑кодируются с указанным объектом трансформации. Обратитесь к спецификации TopoJSON для получения более подробной информации об объекте трансформации. Значение по умолчанию — `null`.

### См. также

* class [TopoJsonTransform](../../topojsontransform/)
* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


