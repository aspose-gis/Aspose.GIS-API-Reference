---
title: "Sınıf Unit"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing.Unit sınıfı. Ölçüm birimini temsil eder"
type: docs
weight: 4740
url: /tr/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

Ölçü birimini temsil eder.

```csharp
public class Unit : IdentifiableObject
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | Yeni bir örnek oluştur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | Dereceleri temsil eden Birimi al. |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | Metreleri temsil eden Birimi al. |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | Radyanları temsil eden Birimi al. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Eğer bu nesnenin tanımlayıcısı EPSG tanımlayıcısı ise kodunu döndürür. Aksi takdirde -1 döndürür. |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | Bu bir uzunluk birimi ise metreye çarpan, bu bir açı birimi ise radyana çarpan. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bu tanımlanabilir nesnenin tanımlayıcısı. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Bu nesnenin adı. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | Bu örnek tarafından tanımlanan birime argümanı dönüştürür. |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | Bu örnek tarafından tanımlanan birimden argümanı radyanlara veya metreye dönüştürür. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |

### Ayrıca Bakınız

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


