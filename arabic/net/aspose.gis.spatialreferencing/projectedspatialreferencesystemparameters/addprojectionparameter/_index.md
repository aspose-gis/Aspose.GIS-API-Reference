---
title: "ProjectedSpatialReferenceSystemParameters.AddProjectionParameter"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة ProjectedSpatialReferenceSystemParameters. تُضيف معلمة إسقاط إلى هذا SRS. إذا تم إضافة معلمة بنفس الاسم مسبقًا، قم بتحديثها."
type: docs
weight: 100
url: /ar/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/
---
## ProjectedSpatialReferenceSystemParameters.AddProjectionParameter method

يضيف معلمة إسقاط إلى هذا SRS. إذا تم إضافة معلمة بهذا الاسم مسبقًا - يتم تحديثها.

```csharp
public void AddProjectionParameter(string parameterName, double value)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| parameterName | String | اسم معلمة الإسقاط. |
| value | Double | قيمة المعلمة. يجب أن تكون وحدة القيمة في [`LinearUnit`](../linearunit/) أو [`AngularUnit`](../../geographicspatialreferencesystem/angularunit/) من [`Base`](../base/). |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | *parameterName* فارغ. |

### انظر أيضًا

* class [ProjectedSpatialReferenceSystemParameters](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projectedspatialreferencesystemparameters/)
* assembly [Aspose.GIS](../../../)


