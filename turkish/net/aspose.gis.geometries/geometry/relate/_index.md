---
title: "Geometry.Relate"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometri ile belirtilen bir geometrinin DE9IM kesişim matrisinin sağlanan desenle eşleşip eşleşmediğini belirler."
type: docs
weight: 300
url: /tr/net/aspose.gis.geometries/geometry/relate/
---
## Geometry.Relate method

Bu geometri ve belirtilen geometri için DE-9IM kesişim matrisinin sağlanan desenle eşleşip eşleşmediğini belirler.

```csharp
public bool Relate(IGeometry other, string intersectionPatternMatrix)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Bir geometri. |
| intersectionPatternMatrix | String | Uyması gereken bir desen. Bu, uzunluğu 9 olan bir dize olmalıdır. Dizedeki her karakter, bir kesişimin beklenen boyutunu temsil eder: karakter 0 - geometrilerin iç kısımları arasında. karakter 1 - bu geometrinin iç kısmı ile başka bir geometrinin sınırı arasında. karakter 2 - bu geometrinin iç kısmı ile başka bir geometrinin dış kısmı arasında. karakter 3 - bu geometrinin sınırı ile başka bir geometrinin iç kısmı arasında. karakter 4 - geometrilerin sınırları arasında. karakter 5 - bu geometrinin sınırı ile başka bir geometrinin dış kısmı arasında. karakter 6 - bu geometrinin dış kısmı ile başka bir geometrinin iç kısmı arasında. karakter 7 - bu geometrinin dış kısmı ile başka bir geometrinin sınırı arasında. karakter 8 - geometrilerin dış kısımları arasında. Her karakter için olası değerler: * - herhangi bir değer;F - kesişim yok;T - herhangi bir kesişim;0 - nokta kesişimi (ör. ortak nokta);1 - çizgi kesişimi (ör. ortak çizgi segmenti);2 - alan kesişimi (ör. ortak çokgen bölgesi); Örneğin, "F0*******" kesişim deseni, geometrilerin iç kısımları arasında kesişim olmaması ve geometrilerin sınırları arasında bir nokta kesişimi olması gerektiği anlamına gelir. Daha fazla detay için OpenGIS Simple Features Specification'daki kesişim matrisi deseni bölümüne bakınız. |

### Dönüş Değeri

`true` eğer bu kesişim matrisi desene uyuyorsa; `false` aksi takdirde.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | *other* `null` değerindedir. |
| ArgumentException | Geometrilerden biri, işlemin tamamlanamamasına neden olacak şekilde geçersiz. |
| ArgumentException | Geometrilerin [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) eşdeğer değildir. Geometrileri aynı mekansal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

## Açıklamalar

Bu yöntem DE-9IM kesişim matrisini oluşturur ve desene karşılaştırır. DE-9IM kesişim matrisi hakkında daha fazla ayrıntı için OpenGIS Simple Features Specification'a bakın.

## Örnekler

Aşağıdaki kod:

```csharp
geometry.Relate(other, "T*F**FFF*");
```

geometrilerin mekansal olarak eşit olup olmadığını tespit eder.

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


