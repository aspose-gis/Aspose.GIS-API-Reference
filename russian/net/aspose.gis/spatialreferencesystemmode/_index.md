---
title: "Перечисление SpatialReferenceSystemMode"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.SpatialReferenceSystemMode enum. Указывает режим записи системы пространственных ссылок SRS в базе данных, если это неизвестная SRS"
type: docs
weight: 4470
url: /ru/net/aspose.gis/spatialreferencesystemmode/
---
## SpatialReferenceSystemMode enumeration

Указывает режим записи Spatial Reference System (SRS) в базе данных, если она неизвестна.

```csharp
public enum SpatialReferenceSystemMode
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| ThrowException | `0` | Выбрасывать исключения, если это неизвестная SRS для базы данных. |
| WriteInSystemTable | `1` | Записывать информацию SRS в системную таблицу, если это неизвестная SRS для базы данных. |
| SetupToZero | `2` | Устанавливать SRID геометрии в 'zero', если это неизвестная SRS для базы данных. |

### См. также

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


