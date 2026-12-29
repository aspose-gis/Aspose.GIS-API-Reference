---
title: "GmlOptions.SchemaLocation"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "خاصية GmlOptions. قائمة مفصولة بمسافات من أزواج URI. أول URI في كل زوج هو URI للمساحة الاسمية، والـ URI الثاني هو مسار إلى مخطط XML للمساحة الاسمية. إذا تم تعيينه إلى null، سيحاول GmlDriver قراءة schemaLocation من العنصر الجذري للوثيقة. القيمة الافتراضية هي null"
type: docs
weight: 50
url: /ar/net/aspose.gis.formats.gml/gmloptions/schemalocation/
---
## GmlOptions.SchemaLocation property

قائمة مفصولة بمسافات من أزواج URI. أول URI في كل زوج هو URI للمساحة الاسمية، والـ URI الثاني هو مسار إلى مخطط XML للمساحة الاسمية. إذا تم تعيينه إلى `null`، فإن [`GmlDriver`](../../gmldriver/) سيحاول قراءة schemaLocation من العنصر الجذري للوثيقة. القيمة الافتراضية هي `null`.

```csharp
public string SchemaLocation { get; set; }
```

## ملاحظات

يستخدم Aspose.GIS مخطط XML لملف GML لإنشاء [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/). بشكل افتراضي، يتم استخراج موقع المخطط من خاصية schemaLocation. إذا لم توجد هذه الخاصية أو أشارت إلى موقع غير صالح، سيفشل Aspose.GIS في قراءة ملف GML. في هذه الحالة - اضبط هذا الخيار، حتى يتمكن Aspose.GIS من تحميل المخطط.

## أمثلة

"http://site.com/namespace http://site.com/schema.xsd"

### انظر أيضًا

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


