---
title: "Sınıf PrecisionModel"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.PrecisionModel sınıfı. PrecisionModel bir koordinattaki anlamlı basamak sayısını belirtir"
type: docs
weight: 3700
url: /tr/net/aspose.gis/precisionmodel/
---
## PrecisionModel class

`PrecisionModel` bir koordinattaki anlamlı basamak sayısını belirtir.

```csharp
public abstract class PrecisionModel : IEquatable<PrecisionModel>
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| static [Exact](../../aspose.gis/precisionmodel/exact/) { get; } | Tam bir hassasiyet modeli döndürür. Tam hassasiyet modeline göre bir double değerindeki tüm basamaklar anlamlıdır. |
| [IsExact](../../aspose.gis/precisionmodel/isexact/) { get; } | Bu hassasiyet modelinin tam olup olmadığını gösteren bir değer alır. |
| [IsRounding](../../aspose.gis/precisionmodel/isrounding/) { get; } | Bu hassasiyet modelinin yuvarlama olup olmadığını gösteren bir değer alır. |
| abstract [SignificantDigits](../../aspose.gis/precisionmodel/significantdigits/) { get; } | Yuvarlama ise bir hassasiyet modelindeki anlamlı basamak sayısını alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [Rounding](../../aspose.gis/precisionmodel/rounding/)(int) | Yuvarlama hassasiyet modeli döndürür. Yuvarlama hassasiyet modeline göre yalnızca sınırlı sayıda basamak anlamlıdır. |
| override [Equals](../../aspose.gis/precisionmodel/equals/#equals_1)(object) | Geçerli nesnenin aynı türdeki başka bir nesneye eşit olup olmadığını gösterir. |
| [Equals](../../aspose.gis/precisionmodel/equals/#equals)(PrecisionModel) | Geçerli nesnenin aynı türdeki başka bir nesneye eşit olup olmadığını gösterir. |
| override [GetHashCode](../../aspose.gis/precisionmodel/gethashcode/)() | Varsayılan hash işlevi olarak hizmet verir. |
| [operator ==](../../aspose.gis/precisionmodel/op_equality/) | == operatörünü uygular. |
| [operator !=](../../aspose.gis/precisionmodel/op_inequality/) | != operatörünü uygular. |

## Açıklamalar

PrecisionModel'in iki türü vardır: Tam `PrecisionModel` (tüm basamaklar anlamlı); Yuvarlanmış `PrecisionModel` (bazı basamaklar anlamlı). Bir `PrecisionModel`, geometrileri yazarken veya okurken koordinatları yuvarlamak için [`VectorLayer`](../vectorlayer/) üzerine [`DriverOptions`](../driveroptions/) aracılığıyla ayarlanabilir.

### Ayrıca Bakınız

* property [XYPrecisionModel](../driveroptions/xyprecisionmodel/)
* property [ZPrecisionModel](../driveroptions/zprecisionmodel/)
* property [MPrecisionModel](../driveroptions/mprecisionmodel/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


