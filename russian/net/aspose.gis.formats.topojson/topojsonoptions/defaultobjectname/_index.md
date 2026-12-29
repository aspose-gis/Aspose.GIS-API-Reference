---
title: "TopoJsonOptions.DefaultObjectName"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство TopoJsonOptions. Имя объекта, в который элементы помещаются по умолчанию."
type: docs
weight: 20
url: /ru/net/aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/
---
## TopoJsonOptions.DefaultObjectName property

Имя объекта, в который по умолчанию помещаются объекты (features).

```csharp
public string DefaultObjectName { get; set; }
```

## Примечания

Это параметр записи — он не влияет на чтение. TopoJSON может содержать произвольное количество именованных объектов. Каждый такой объект может содержать несколько элементов. Чтобы указать, в какой объект поместить ваш элемент, используйте свойство [`ObjectNameAttribute`](../objectnameattribute/). Если атрибут с именем [`ObjectNameAttribute`](../objectnameattribute/) имеет значение `null` или не установлен для некоторого элемента, этот элемент добавляется в объект с именем `DefaultObjectName`. Если атрибут с именем [`ObjectNameAttribute`](../objectnameattribute/) отсутствует в коллекции [`Attributes`](../../../aspose.gis/vectorlayer/attributes/), все элементы помещаются в объект с именем [`ObjectNameAttribute`](../objectnameattribute/). Значение по умолчанию — "unnamed".

### См. также

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


