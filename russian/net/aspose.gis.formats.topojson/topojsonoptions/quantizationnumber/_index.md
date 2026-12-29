---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство TopoJsonOptions. Указывает число квантования, используемое для квантования координат и дельта‑кодирования дуг в результирующем TopoJSON."
type: docs
weight: 50
url: /ru/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

Указывает число квантизации, используемое для квантизации координат и дельта‑кодирования дуг в выходном TopoJSON.

```csharp
public int? QuantizationNumber { get; set; }
```

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Аргумент меньше двух. |

## Примечания

Это параметр записи — он не влияет на чтение. Этот параметр взаимно исключает [`Transform`](../transform/) — только один из этих двух параметров может быть не `null`. Если он не `null`, координаты выходного TopoJSON квантируются, а дуги дельта‑кодируются с указанным числом квантования. Число квантования определяет максимальное количество представимых значений на измерение в полученных квантованных координатах; обычно выбирается степень десяти. Значение по умолчанию — `null`.

### См. также

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


