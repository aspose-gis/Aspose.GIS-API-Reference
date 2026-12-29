---
title: "GmlOptions.SchemaLocation"
second_title: "Справочник API Aspose.GIS для .NET"
description: "GmlOptions свойство. Список пар URI, разделённых пробелом. Первый URI в каждой паре — URI пространства имён, второй URI — путь к XML‑схеме пространства имён. Если установлено в null, GmlDriver попытается прочитать schemaLocation из корневого элемента документа. По умолчанию null."
type: docs
weight: 50
url: /ru/net/aspose.gis.formats.gml/gmloptions/schemalocation/
---
## GmlOptions.SchemaLocation property

Список пар URI, разделённых пробелом. Первый URI в каждой паре — URI пространства имён, второй URI — путь к XML‑схеме пространства имён. Если установить `null`, [`GmlDriver`](../../gmldriver/) попытается прочитать schemaLocation из корневого элемента документа. По умолчанию `null`.

```csharp
public string SchemaLocation { get; set; }
```

## Примечания

Aspose.GIS использует XML‑схему GML‑файла для создания [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/). По умолчанию местоположение схемы извлекается из атрибута schemaLocation. Если такого атрибута нет или он указывает на недействительное местоположение, Aspose.GIS не сможет прочитать GML‑файл. В этом случае установите эту опцию, чтобы Aspose.GIS мог загрузить схему.

## Примеры

"http://site.com/namespace http://site.com/schema.xsd"

### См. также

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


