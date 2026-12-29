---
title: "TopoJsonOptions.ObjectNameAttribute"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство TopoJsonOptions. Имя атрибута, отражающего название объекта, содержащего объект."
type: docs
weight: 40
url: /ru/net/aspose.gis.formats.topojson/topojsonoptions/objectnameattribute/
---
## TopoJsonOptions.ObjectNameAttribute property

Имя атрибута, отражающего имя объекта, содержащего объект (feature).

```csharp
public string ObjectNameAttribute { get; set; }
```

## Примечания

TopoJSON может содержать произвольное количество именованных объектов. Каждый такой объект может содержать несколько элементов. Обратитесь к спецификации TopoJSON для получения более подробной информации об именованных объектах. При чтении TopoJSON это свойство указывает, какой атрибут должен отражать название объекта, содержащего элемент. При записи TopoJSON это свойство указывает, какой атрибут следует использовать для группировки элементов в объектах. Значение по умолчанию — "topojson_object_name".

### См. также

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


