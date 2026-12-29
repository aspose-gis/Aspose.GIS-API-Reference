---
title: "AbstractPath.Open"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة AbstractPath. تفتح هذا AbstractPath كملف."
type: docs
weight: 120
url: /ar/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

يفتح هذا `AbstractPath` كملف.

```csharp
public abstract Stream Open(FileAccess access)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| وصول | FileAccess | يحدد مجموعة فرعية من العمليات التي يمكن إجراؤها على Stream. |

### قيمة الإرجاع

دفق (Stream) مفتوح باستخدام FileAccess المحدد.

## ملاحظات

إذا كان *access* يحتوي على علامة Write مضبوطة، ولم يكن الملف موجودًا، يجب على الوريث إنشاؤه. يمكن فتح `AbstractPath` عدة مرات بواسطة `Aspose.GIS`. هذا مطلوب لقراءة ملف بشكل مستقل باستخدام تدفقات متعددة. لا ينبغي عليك تخزين النتيجة في الذاكرة المؤقتة بل يجب إرجاع تدفق جديد في كل مرة تُستدعى فيها هذه الطريقة.

### انظر أيضًا

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


