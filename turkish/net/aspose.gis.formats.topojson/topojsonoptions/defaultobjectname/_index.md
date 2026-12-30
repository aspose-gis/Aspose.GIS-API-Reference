---
title: "TopoJsonOptions.DefaultObjectName"
second_title: "Aspose.GIS for .NET API Referansı"
description: "TopoJsonOptions özelliği. Özelliklerin varsayılan olarak yerleştirildiği nesnenin adı"
type: docs
weight: 20
url: /tr/net/aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/
---
## TopoJsonOptions.DefaultObjectName property

Özelliklerin varsayılan olarak yerleştirildiği nesnenin adı.

```csharp
public string DefaultObjectName { get; set; }
```

## Açıklamalar

Bu bir yazma seçeneğidir - okuma üzerinde etkisi yoktur. TopoJSON, herhangi sayıda adlandırılmış nesne içerebilir. Her bir nesne birden fazla özellik barındırabilir. Özelliğinizi hangi nesneye koyacağınızı belirtmek için [`ObjectNameAttribute`](../objectnameattribute/) özelliğini kullanın. Eğer [`ObjectNameAttribute`](../objectnameattribute/) adlı öznitelik bazı özellikler için `null` ise veya ayarlanmamışsa, bu özellik `DefaultObjectName` adlı nesneye eklenir. Eğer [`ObjectNameAttribute`](../objectnameattribute/) adlı öznitelik [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) koleksiyonunda bulunmuyorsa, tüm özellikler [`ObjectNameAttribute`](../objectnameattribute/) adlı nesneye yerleştirilir. Varsayılan değer "unnamed".

### Ayrıca Bakınız

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


