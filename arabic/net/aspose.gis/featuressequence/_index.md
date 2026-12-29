---
title: "الفئة FeaturesSequence"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "الفئة Aspose.Gis.FeaturesSequence. تمثل FeaturesSequence مجموعة من العناصر المتجهية"
type: docs
weight: 1660
url: /ar/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence` تمثل مجموعة من العناصر المتجهية.

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | يحصل على مجموعة السمات المخصصة للعناصر في هذا [`VectorLayer`](../vectorlayer/). |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | يحصل على نظام الإحداثيات المكانية لهذا التسلسل من الميزات. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | يعيد عدّادًا يتنقل عبر المجموعة. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | يحصل على الامتداد المكاني لهذه الطبقة. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | يحفظ تسلسل الميزات إلى الطبقة. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | يحفظ تسلسل الميزات إلى الطبقة. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | يحفظ تسلسل الميزات إلى الطبقة. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | يحفظ تسلسل الميزات إلى الطبقة. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | تقسيم الميزات حسب نوع الهندسة. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | يختار الميزات التي قيمة سمةها تساوي القيمة المقدمة. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | يختار الميزات التي قيمة سمةها أكبر من القيمة المقدمة. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | يختار الميزات التي قيمة سمةها أكبر أو تساوي القيمة المقدمة. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | يفلتر الميزات بناءً على الامتداد. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | يفلتر الميزات بناءً على اتحاد جميع الهندسات في تسلسل ميزات آخر. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | يفلتر الميزات بناءً على الهندسة المقدمة. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | دمج معايير الاختيار في استعلام واحد باستخدام linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | يختار الميزات التي قيمة سمةها لا تساوي القيمة المقدمة. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | يختار الميزات التي سمةها لا تساوي null. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | يختار الميزات التي سمةها تساوي null. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | يختار الميزات التي تم تعيين سمة لها. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | يختار الميزات التي قيمة سمةها أصغر من القيمة المقدمة. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | يختار الميزات التي قيمة سمةها أصغر أو تساوي القيمة المقدمة. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | يختار العناصر حيث السمة المحددة غير مُعينة. |

### انظر أيضًا

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


