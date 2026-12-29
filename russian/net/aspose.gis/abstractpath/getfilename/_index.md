---
title: "AbstractPath.GetFileName"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод AbstractPath. Возвращает имя файла и расширение этого AbstractPath"
type: docs
weight: 80
url: /ru/net/aspose.gis/abstractpath/getfilename/
---
## AbstractPath.GetFileName method

Возвращает имя файла и расширение этого [`AbstractPath`](../).

```csharp
public string GetFileName()
```

### Возвращаемое значение

Символы после последнего символа [`Separator`](../separator/) в [`Location`](../location/). Если последний символ является символом [`Separator`](../separator/), возвращается пустая строка. Если в [`Location`](../location/) нет символов [`Separator`](../separator/), возвращается сама [`Location`](../location/).

## Примеры

Для `AbstractPath` с [`Location`](../location/) равным `"/directory/file.txt"` и [`Separator`](../separator/) равным `'/'`, этот метод возвращает `"file.txt"`.

### См. также

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


