---
title: "VectorMapLayer.ImportSldFromString"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод VectorMapLayer. Импортирует стиль из указанной строки Styled Layer Descriptor."
type: docs
weight: 70
url: /ru/net/aspose.gis.rendering/vectormaplayer/importsldfromstring/
---
## VectorMapLayer.ImportSldFromString method

Импортирует стиль из указанной строки Styled Layer Descriptor.

```csharp
public void ImportSldFromString(string sld, SldImportOptions options = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sld | String | Styled Layer Descriptor. |
| параметры | SldImportOptions | Параметры импорта. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| XmlException | Произошла ошибка при разборе XML. |
| FormatException | В XML не найден стиль SLD. |

## Примечания

Этот метод перезаписывает значение свойства [`Symbolizer`](../symbolizer/).

### См. также

* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


