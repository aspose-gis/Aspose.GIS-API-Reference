---
title: "AbstractPath.Combine"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة AbstractPath. تجمع هذا AbstractPath مع مكونات المسار المحددة."
type: docs
weight: 50
url: /ar/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

يجمع هذا [`AbstractPath`](../) مع مكونات المسار المحددة.

```csharp
public virtual AbstractPath Combine(string location)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| location | String | مكون مسار لإضافته إلى هذا [`AbstractPath`](../). |

### قيمة الإرجاع

مسار جديد [`AbstractPath`](../) يشير إلى [`Location`](../location/) هو مزيج من مواقع هذا [`AbstractPath`](../) والوسيط.

## ملاحظات

عادةً لا يجب أن يتم تجاوز هذه الطريقة من قبل وريث. التنفيذ الافتراضي يربط هذا [`Location`](../location/) مع الوسيط ويستدعي طريقة [`WithLocation`](../withlocation/) مع السلسلة المربوطة كوسيط. يتم تعريف نتيجة الجمع على النحو التالي: إذا كان الوسيط يبدأ بـ [`Separator`](../separator/)، تكون نتيجة الجمع مساوية للوسيط؛ وإلا، إذا كان [`Location`](../location/) ينتهي بـ [`Separator`](../separator/)، تكون نتيجة الجمع مساوية لـ ` + `؛ وإلا، تكون النتيجة مساوية لـ ` + + `

### انظر أيضًا

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


