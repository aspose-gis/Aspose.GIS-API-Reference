---
title: "VectorMapLayer.ImportSld"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод VectorMapLayer. Импортирует стиль из файла Styled Layer Descriptor, расположенного по указанному пути."
type: docs
weight: 60
url: /ru/net/aspose.gis.rendering/vectormaplayer/importsld/
---
## ImportSld(string, SldImportOptions) {#importsld_1}

Импортирует стиль из файла Styled Layer Descriptor, расположенного по указанному пути.

```csharp
public void ImportSld(string path, SldImportOptions options = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу Styled Layer Descriptor. |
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

---

## ImportSld(AbstractPath, SldImportOptions) {#importsld}

Импортирует стиль из файла Styled Layer Descriptor, расположенного по указанному пути.

```csharp
public void ImportSld(AbstractPath path, SldImportOptions options = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу Styled Layer Descriptor. |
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

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


