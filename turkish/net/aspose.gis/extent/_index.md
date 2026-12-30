---
title: "Sınıf Extent"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Extent sınıfı. İki boyutlu uzamsal sınırlayıcı kutu"
type: docs
weight: 1610
url: /tr/net/aspose.gis/extent/
---
## Extent class

İki boyutlu uzamsal sınırlama kutusu.

```csharp
public class Extent : IEquatable<Extent>
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Extent](extent/#constructor)() | Yeni bir örnek oluşturur. |
| [Extent](extent/#constructor_1)(SpatialReferenceSystem) | Yeni bir örnek oluşturur. |
| [Extent](extent/#constructor_2)(double, double, double, double, SpatialReferenceSystem) | Yeni bir örnek oluşturur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Center](../../aspose.gis/extent/center/) { get; } | Extent'in merkezi. |
| [Height](../../aspose.gis/extent/height/) { get; } | Extent'in yüksekliği. |
| [IsValid](../../aspose.gis/extent/isvalid/) { get; } | Bu `Extent`'in geçerli olup olmadığını belirler. |
| [SpatialReferenceSystem](../../aspose.gis/extent/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) bu extent ile ilişkilidir. [`SpatialReferenceSystem`](./spatialreferencesystem/) bilinmiyorsa `null` olabilir. Extent'i farklı uzamsal referans sistemleri arasında dönüştürmek için [`GetTransformed`](./gettransformed/) kullanın. |
| [Width](../../aspose.gis/extent/width/) { get; } | Kapsamın genişliği. |
| [XMax](../../aspose.gis/extent/xmax/) { get; set; } | X koordinatının maksimum değeri. |
| [XMin](../../aspose.gis/extent/xmin/) { get; set; } | X koordinatının minimum değeri. |
| [YMax](../../aspose.gis/extent/ymax/) { get; set; } | Y koordinatının maksimum değeri. |
| [YMin](../../aspose.gis/extent/ymin/) { get; set; } | Y koordinatının minimum değeri. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Clone](../../aspose.gis/extent/clone/)() | Bu örneği klonlar. |
| [Contains](../../aspose.gis/extent/contains/#contains)(Extent) | Bu kapsamın argümanı içerip içermediğini belirler. |
| [Contains](../../aspose.gis/extent/contains/#contains_1)(IGeometry) | Bu kapsamın argümanı içerip içermediğini belirler. |
| [Contains](../../aspose.gis/extent/contains/#contains_2)(double, double) | Bu kapsamın, argümanlar tarafından tanımlanan bir koordinatı içerip içermediğini belirler. |
| [Equals](../../aspose.gis/extent/equals/#equals)(Extent) | Geçerli nesnenin aynı türdeki başka bir nesneye eşit olup olmadığını gösterir. |
| override [Equals](../../aspose.gis/extent/equals/#equals_1)(object) | Belirtilen nesnenin geçerli nesneye eşit olup olmadığını belirler. |
| override [GetHashCode](../../aspose.gis/extent/gethashcode/)() | Varsayılan hash işlevi olarak hizmet verir. |
| [GetTransformed](../../aspose.gis/extent/gettransformed/)(SpatialReferenceSystem) | Bu kapsamı içeren belirtilen [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) içinde yeni bir kapsam döndürür. |
| [Grow](../../aspose.gis/extent/grow/#grow)(Extent) | Bu kapsamı, argümanı içerecek şekilde genişletir. |
| [Grow](../../aspose.gis/extent/grow/#grow_1)(double, double) | Bu kapsamı, belirtilen noktayı içerecek şekilde genişletir. |
| [GrowX](../../aspose.gis/extent/growx/)(double) | Bu kapsamı X ekseni boyunca, belirtilen değeri içerecek şekilde genişletir. |
| [GrowY](../../aspose.gis/extent/growy/)(double) | Bu kapsamı Y ekseni boyunca, belirtilen değeri içerecek şekilde genişletir. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects)(Extent) | Bu kapsamın argümanla kesişip kesişmediğini belirler. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects_1)(IGeometry) | Bu kapsamın argümanla kesişip kesişmediğini belirler. |
| [Normalize](../../aspose.gis/extent/normalize/)() | [`XMin`](./xmin/) ile [`XMax`](./xmax/)`'ı, [`Width`](./width/) negatifse ve [`YMin`](./ymin/) ile [`YMax`](./ymax/)`'ı, [`Height`](./height/) negatifse değiştirir. |
| [ToPolygon](../../aspose.gis/extent/topolygon/)() | Bu kapsamı onu temsil eden dikdörtgen bir çokgene dönüştürür. |
| override [ToString](../../aspose.gis/extent/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| [operator ==](../../aspose.gis/extent/op_equality/) | '==' operatörünü uygular. |
| [operator !=](../../aspose.gis/extent/op_inequality/) | '!=' operatörünü uygular. |

### Ayrıca Bakınız

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


