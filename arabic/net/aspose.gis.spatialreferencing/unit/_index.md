---
title: "فئة Unit"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "فئة Aspose.Gis.SpatialReferencing.Unit. تمثل وحدة القياس"
type: docs
weight: 4740
url: /ar/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

يمثل وحدة القياس.

```csharp
public class Unit : IdentifiableObject
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | إنشاء نسخة جديدة. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | احصل على الوحدة التي تمثل الدرجات. |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | احصل على الوحدة التي تمثل الأمتار. |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | احصل على الوحدة التي تمثل الراديان. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | إذا كان معرف هذا الكائن هو معرف EPSG - أرجع رمزه. وإلا - أرجع -1. |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | عامل التحويل إلى المتر إذا كانت وحدة طول، وعامل التحويل إلى الراديان إذا كانت وحدة زاوية. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | معرف هذا الكائن القابل للتعريف. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | اسم هذا الكائن. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | يقوم بتحويل الوسيط إلى الوحدة، كما هو موصوف في هذه الحالة. |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | يقوم بتحويل الوسيط من الوحدة، كما هو موصوف في هذه الحالة، إلى راديان أو أمتار. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | يرجع سلسلة تمثل الكائن الحالي. |

### انظر أيضًا

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


