---
title: "AbstractPath.Open"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод AbstractPath. Открывает этот AbstractPath как файл"
type: docs
weight: 120
url: /ru/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

Открывает этот `AbstractPath` как файл.

```csharp
public abstract Stream Open(FileAccess access)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| доступ | FileAccess | Указывает подмножество операций, которые могут быть выполнены над Stream. |

### Возвращаемое значение

Поток, открытый с указанным FileAccess.

## Примечания

Если у *access* установлен флаг Write и файл не существует, наследник должен создать его. `AbstractPath` может быть открыт несколько раз библиотекой `Aspose.GIS`. Это необходимо для независимого чтения файла несколькими потоками. Не следует кэшировать результат, а вместо этого возвращать новый Stream каждый раз при вызове этого метода.

### См. также

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


