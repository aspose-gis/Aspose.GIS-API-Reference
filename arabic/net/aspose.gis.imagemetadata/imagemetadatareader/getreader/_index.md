---
title: "ImageMetadataReader.GetReader"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة ImageMetadataReader. ينشئ مثيل قارئ لعلامات EXIF"
type: docs
weight: 10
url: /ar/net/aspose.gis.imagemetadata/imagemetadatareader/getreader/
---
## GetReader(string) {#getreader_1}

ينشئ مثيل قارئ لوسوم EXIF

```csharp
public static ImageMetadataReader GetReader(string fileName)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| fileName | String | الاسم الكامل لملف الصورة. |

### قيمة الإرجاع

مثيل قارئ البيانات الوصفية

## ملاحظات

سيتم قفل ملف الصورة للتغييرات حتى يتم تنفيذ Dispose للقارئ.

### انظر أيضًا

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)

---

## GetReader(Stream) {#getreader}

ينشئ مثيل قارئ لوسوم EXIF

```csharp
public static ImageMetadataReader GetReader(Stream stream)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | Stream | دفق مصدر بيانات الصورة |

### قيمة الإرجاع

مثيل قارئ البيانات الوصفية

## ملاحظات

من المهم عدم إغلاق دفق المصدر حتى يتم تنفيذ Dispose للقارئ.

### انظر أيضًا

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)


