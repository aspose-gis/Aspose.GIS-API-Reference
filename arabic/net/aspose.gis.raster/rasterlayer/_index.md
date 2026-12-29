---
title: "الفئة RasterLayer"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "الفئة Aspose.Gis.Raster.RasterLayer. تمثل طبقة راستر."
type: docs
weight: 3830
url: /ar/net/aspose.gis.raster/rasterlayer/
---
## RasterLayer class

يمثل طبقة راستر.

```csharp
public abstract class RasterLayer : IDisposable
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| abstract [BandCount](../../aspose.gis.raster/rasterlayer/bandcount/) { get; } | يحصل على عدد الحزم في طبقة الراستر. |
| [Bounds](../../aspose.gis.raster/rasterlayer/bounds/) { get; } | يحصل على حدود الراستر. |
| abstract [CellSize](../../aspose.gis.raster/rasterlayer/cellsize/) { get; } | يحصل على حجم الخلية أو البكسل للراستر. |
| abstract [Driver](../../aspose.gis.raster/rasterlayer/driver/) { get; } | يحصل على [`Driver`](./driver/) الذي أنشأ هذه الطبقة. |
| abstract [Height](../../aspose.gis.raster/rasterlayer/height/) { get; } | يحصل على ارتفاع الراستر بالبكسل. كما يُعرف أيضًا بعدد الصفوف. |
| abstract [NoDataValues](../../aspose.gis.raster/rasterlayer/nodatavalues/) { get; } | يحصل على القيم التي تمثل الخلفية أو 'لا بيانات' للراستر. |
| abstract [SpatialReferenceSystem](../../aspose.gis.raster/rasterlayer/spatialreferencesystem/) { get; } | يحصل على نظام الإحداثيات المكانية للراستر. يمكن أن يكون `null` إذا كان غير معروف. |
| abstract [UpperLeftX](../../aspose.gis.raster/rasterlayer/upperleftx/) { get; } | يحصل على الإحداثي x للزاوية العلوية اليسرى للراستر. |
| abstract [UpperLeftY](../../aspose.gis.raster/rasterlayer/upperlefty/) { get; } | يحصل على الإحداثي y للزاوية العلوية اليسرى للراستر. |
| abstract [Width](../../aspose.gis.raster/rasterlayer/width/) { get; } | يحصل على عرض الراستر بالبكسل. كما يُعرف أيضًا بعدد الأعمدة. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop_1)(double[]) | يقص طبقة الراستر باستخدام قناع حزمة). |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop)(IGeometry, double[]) | يقص طبقة الراستر باستخدام شكل (وقناع حزمة). |
| [Dispose](../../aspose.gis.raster/rasterlayer/dispose/)() | يطلق الموارد المستخدمة بواسطة `RasterLayer`. |
| abstract [GetBand](../../aspose.gis.raster/rasterlayer/getband/)(int) | يحصل على حزمة وفق الفهرس المحدد. |
| virtual [GetExtent](../../aspose.gis.raster/rasterlayer/getextent/)() | يحسب الامتداد المكاني لهذه الطبقة. |
| [GetSpatialPoint](../../aspose.gis.raster/rasterlayer/getspatialpoint/)(int, int) | يحول العمود والصف المحددين إلى الإحداثيات المكانية. |
| [GetStatistics](../../aspose.gis.raster/rasterlayer/getstatistics/)(int, bool) | احسب إحصاءات ملخصة تتكون من العدد، المجموع، المتوسط، الحد الأدنى، الحد الأقصى. |
| [GetValues](../../aspose.gis.raster/rasterlayer/getvalues/)(int, int) | يقرأ القيم في الخلية المحددة. |
| [GetValuesDump](../../aspose.gis.raster/rasterlayer/getvaluesdump/)(RasterRect) | يقرأ القيم في الكتلة المحددة كمصفوفة ذات بعد واحد. |
| [GetValuesOnExpression](../../aspose.gis.raster/rasterlayer/getvaluesonexpression/)(RasterRect, RasterReadExpression) | يقرأ ويعالج قيم النطاق في تعبير. |
| override [ToString](../../aspose.gis.raster/rasterlayer/tostring/)() | يرجع سلسلة تمثل الكائن الحالي. |
| [Warp](../../aspose.gis.raster/rasterlayer/warp/)(WarpOptions) | يشوه طبقة الراستر إلى أخرى. |

### انظر أيضًا

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


