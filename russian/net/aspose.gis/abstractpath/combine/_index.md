---
title: "AbstractPath.Combine"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод AbstractPath. Объединяет этот AbstractPath с указанными компонентами пути."
type: docs
weight: 50
url: /ru/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

Объединяет этот [`AbstractPath`](../) с указанными компонентами пути.

```csharp
public virtual AbstractPath Combine(string location)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| location | String | Компонент пути, который добавляется к этому [`AbstractPath`](../). |

### Возвращаемое значение

Новый [`AbstractPath`](../), указывающий на [`Location`](../location/), являющийся комбинацией местоположений этого [`AbstractPath`](../) и аргумента.

## Примечания

Обычно этот метод не должен переопределяться наследником. Реализация по умолчанию конкатенирует этот [`Location`](../location/) с аргументом и вызывает метод [`WithLocation`](../withlocation/) с полученной строкой в качестве аргумента. Результат комбинации определяется следующим образом: если аргумент начинается с [`Separator`](../separator/), результат комбинации равен аргументу; иначе, если [`Location`](../location/) заканчивается на [`Separator`](../separator/), результат комбинации равен ` + `; иначе результат равен ` + + `.

### См. также

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


