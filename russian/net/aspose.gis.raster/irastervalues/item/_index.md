---
title: "IRasterValues.Item"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство IRasterValues. Получает значение полосы в виде типа double"
type: docs
weight: 10
url: /ru/net/aspose.gis.raster/irastervalues/item/
---
## IRasterValues indexer

Получает значение полосы как тип `double`.

```csharp
public double this[int bandIndex] { get; }
```

| Параметр | Описание |
| --- | --- |
| bandIndex | Индекс полосы. Нумерация начинается с 0. |

### Возвращаемое значение

Преобразованные значения.

## Примечания

Если тип канала — RawBits, рекомендуется использовать метод [`AsRawBits`](../asrawbits/), чтобы избежать исключений.

### См. также

* interface [IRasterValues](../)
* namespace [Aspose.Gis.Raster](../../irastervalues/)
* assembly [Aspose.GIS](../../../)


