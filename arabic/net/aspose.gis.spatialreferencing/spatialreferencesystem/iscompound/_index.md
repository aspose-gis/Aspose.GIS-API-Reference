---
title: "SpatialReferenceSystem.IsCompound"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "خاصية SpatialReferenceSystem. تُرجع ما إذا كان هذا SRS مركبًا وهو اتحاد بين SRSين. تُعتبر التركيبات التالية من SRS في SRS مركب صالحة: SRS جغرافي + SRS عمودي؛ في هذه الحالة سيكون نوع SRS المركب جغرافي. SRS مسقّط + SRS عمودي؛ في هذه الحالة سيكون نوع SRS المركب مسقّط. إذا اختلفت تركيبة الـ SRSs فإن نوع SRS المركب سيكون غير معروف."
type: docs
weight: 130
url: /ar/net/aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/
---
## SpatialReferenceSystem.IsCompound property

يرجع ما إذا كان هذا SRS مركبًا (اتحاد بين نظامي إحداثيات). تُعتبر التركيبات التالية من SRS في SRS مركب صالحة: Geographic SRS + Vertical SRS، في هذه الحالة سيكون نوع الـ SRS المركب Geographic. Projected SRS + Vertical SRS، في هذه الحالة سيكون نوع الـ SRS المركب Projected. إذا اختلفت تركيبة الـ SRSs، سيكون نوع الـ SRS المركب Unknown.

```csharp
public virtual bool IsCompound { get; }
```

## ملاحظات

في WKT هذا هو COMPD_CS.

### انظر أيضًا

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


