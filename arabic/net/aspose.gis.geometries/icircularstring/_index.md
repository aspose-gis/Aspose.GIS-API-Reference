---
title: "الواجهة ICircularString"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "الواجهة Aspose.Gis.Geometries.ICircularString. منحنى متعدد الرؤوس مع استيفاء دائري بين النقاط"
type: docs
weight: 2740
url: /ar/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

منحنى متعدد الرؤوس مع استيفاء دائري بين النقاط.

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## الطرق

| الاسم | الوصف |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | يحصل على نسخة قابلة للتحرير من هذه الهندسة. |

## ملاحظات

`CircularString` يتكون من مقطع أو أكثر من أقواس دائرية متصلة من النهاية إلى النهاية. تحدد النقاط الثلاث الأولى المقطع الأول. النقطة الأولى هي نقطة بداية القوس. النقطة الثانية هي أي نقطة وسطية على القوس غير نقطة البداية أو النهاية. النقطة الثالثة هي نهاية القوس. يتم تعريف الأقواس اللاحقة بنقاطها الوسطية ونقاط النهاية فقط، حيث تُعرّف نقطة البداية ضمنيًا كنقطة نهاية المقطع السابق.

### انظر أيضًا

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


