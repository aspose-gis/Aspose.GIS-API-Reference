---
title: "Projection.GetParameterValue"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Projection. يحصل على المعامل بالاسم المحدد لهذا الإسقاط"
type: docs
weight: 40
url: /ar/net/aspose.gis.spatialreferencing/projection/getparametervalue/
---
## Projection.GetParameterValue method

يحصل على المعلمة بالاسم المحدد لهذا الإسقاط.

```csharp
public double GetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| الاسم | String | اسم المعلمة. |
| type | ParameterType | نوع المعامل. يحدد عامل الوحدة الذي سيُطبق: إذا كان النوع Linear فإن [`LinearParametersUnit`](../linearparametersunit/) سيُطبق وستكون النتيجة بالمتر. إذا كان النوع Angular فإن [`AngularParametersUnit`](../angularparametersunit/) سيُطبق وستكون النتيجة بالراديان. إذا كان النوع Other فستُرجع قيمة المعامل كما هي. |

### قيمة الإرجاع

معامل بالاسم المحدد.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | المعطى فارغ. |
| InvalidOperationException | لا يوجد معامل بهذا الاسم. |

### انظر أيضًا

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


