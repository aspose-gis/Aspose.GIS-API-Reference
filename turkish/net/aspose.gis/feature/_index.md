---
title: "Feature Sınıfı"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Feature sınıfı. Geometri ve kullanıcı tanımlı özniteliklerden oluşan coğrafi bir özellik."
type: docs
weight: 1620
url: /tr/net/aspose.gis/feature/
---
## Feature class

Geometri ve kullanıcı tanımlı özniteliklerden oluşan bir coğrafi özellik.

```csharp
public class Feature
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Geometry](../../aspose.gis/feature/geometry/) { get; set; } | Özelliğin geometrisini alır veya ayarlar. `null` olamaz, eksik geometriyi göstermek için [`Null`](../../aspose.gis.geometries/geometry/null/) kullanın. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [CopyValues](../../aspose.gis/feature/copyvalues/)(Feature) | Özelliklerden bir başkasının öznitelik değerlerini kopyalar. |
| [GetValue](../../aspose.gis/feature/getvalue/#getvalue)(string) | Bir öznitelik değerini alır. |
| [GetValue&lt;T&gt;](../../aspose.gis/feature/getvalue/#getvalue_1)(string) | Bir öznitelik değerini alır. |
| [GetValueOrDefault](../../aspose.gis/feature/getvalueordefault/#getvalueordefault)(string, object) | Bir öznitelik değerini alır, değer ayarlanmamış veya `null` ise [`DefaultValue`](../featureattribute/defaultvalue/) döndürür. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_1)(string) | Bir öznitelik değerini alır, değer ayarlanmamış veya `null` ise [`DefaultValue`](../featureattribute/defaultvalue/) döndürür. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_2)(string, object) | Bir öznitelik değerini alır, değer ayarlanmamış veya `null` ise [`DefaultValue`](../featureattribute/defaultvalue/) döndürür. |
| [GetValues](../../aspose.gis/feature/getvalues/)(object[], object) | Tüm özniteliklerin değerlerini bir dizi olarak döndürür. |
| [GetValuesDump](../../aspose.gis/feature/getvaluesdump/)(object) | Tüm özniteliklerin değerlerini bir dizi olarak döndürür. Ek bellek tahsisinden kaçınmak için [`GetValues`](./getvalues/) yöntemini kullanmayı düşünün. |
| [GetValuesList&lt;T&gt;](../../aspose.gis/feature/getvalueslist/)(string, string, int) | Öznitelik dizisinin değerlerini bir liste olarak alır. |
| [IsValueNull](../../aspose.gis/feature/isvaluenull/)(string) | Belirtilen öznitelik açıkça `null` değerine ayarlanıp ayarlanmadığını belirler. |
| [IsValueSet](../../aspose.gis/feature/isvalueset/)(string) | Bu özellikte öznitelik değerinin ayarlanıp ayarlanmadığını kontrol eder. |
| [SetValue&lt;T&gt;](../../aspose.gis/feature/setvalue/)(string, T) | Bir öznitelik için yeni bir değer ayarlar. |
| [SetValueNull](../../aspose.gis/feature/setvaluenull/)(string) | Öznitelik değerini `null` olarak ayarlar. |
| [SetValues](../../aspose.gis/feature/setvalues/)(object[]) | Tüm öznitelikler için yeni değerler ayarlar. Tek bir çağrıda değer ayarlamayı kolaylaştırmak için [`CopyValues`](./copyvalues/) yöntemini de kullanmayı düşünün. |
| [UnsetValue](../../aspose.gis/feature/unsetvalue/)(string) | Bu özelliğin öznitelik değerini kaldırır. |

### Ayrıca Bakınız

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


