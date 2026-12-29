---
title: "تعداد SpatialReferenceSystemType"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "تعداد Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType. يمثل نوع نظام الإسناد المكاني"
type: docs
weight: 4720
url: /ar/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

يمثل نوع نظام الإحداثيات المرجعي.

```csharp
public enum SpatialReferenceSystemType
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| Unknown | `0` | القيمة الافتراضية. يمكن إرجاعها من [`Type`](../spatialreferencesystem/type/) إذا كان هذا نظام إسناد مكاني مركب مع تركيبة غير صالحة من أنظمة الإسناد الأساسية. راجع [`IsCompound`](../spatialreferencesystem/iscompound/). |
| Geographic | `1` | نظام الإسناد المكاني الجغرافي يعتمد على الطول الزاوي والعرض الزاوي. يمكن تحويل نظام الإسناد المكاني الجغرافي إلى [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) عبر طريقة [`AsGeographic`](../spatialreferencesystem/asgeographic/). |
| Geocentric | `2` | نظام الإسناد المكاني الجغرافي المركزي هو نظام إسناد ثلاثي الأبعاد كارتيسي مع الأصل في مركز الأرض. يمكن تحويل نظام الإسناد المكاني الجغرافي المركزي إلى [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) عبر طريقة [`AsGeocentric`](../spatialreferencesystem/asgeocentric/). |
| Projected | `3` | نظام الإسناد المكاني الإسقاطي يعتمد على X خطي وY خطي. هو نتيجة تطبيق إسقاط على نظام إسناد مكاني جغرافي. يمكن تحويل نظام الإسناد المكاني الإسقاطي إلى [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) عبر طريقة [`AsProjected`](../spatialreferencesystem/asprojected/). |
| Vertical | `4` | نظام الإسناد المكاني العمودي يصف إحداثية الارتفاع الخطية. يمكن تحويل نظام الإسناد المكاني العمودي إلى [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) عبر طريقة [`AsVertical`](../spatialreferencesystem/asvertical/). |
| Local | `5` | نظام الإسناد المكاني المحلي يربط الإحداثيات ببعض الكائنات، غير الأرض. يمكن تحويل نظام الإسناد المكاني المحلي إلى [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) عبر طريقة [`AsLocal`](../spatialreferencesystem/aslocal/). |

### انظر أيضًا

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


