---
title: "Ellipsoid sınıfı"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing.Ellipsoid sınıfı. Ellipsoid, dünyayı yaklaşık olarak temsil eden bir elipsoiddir."
type: docs
weight: 4520
url: /tr/net/aspose.gis.spatialreferencing/ellipsoid/
---
## Ellipsoid class

Elipsoit, dünyayı yaklaşık olarak temsil eden bir elipsoidi temsil eder.

```csharp
public class Ellipsoid : IdentifiableObject
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Ellipsoid](ellipsoid/)(string, double, double, Identifier) | Yeni bir Ellipsoid oluşturur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| static [Airy](../../aspose.gis.spatialreferencing/ellipsoid/airy/) { get; } | Airy elipsoidi. |
| static [Grs80](../../aspose.gis.spatialreferencing/ellipsoid/grs80/) { get; } | GRS 1980 elipsoidi. |
| static [Wgs72](../../aspose.gis.spatialreferencing/ellipsoid/wgs72/) { get; } | WGS 72 elipsoidi. |
| static [Wgs84](../../aspose.gis.spatialreferencing/ellipsoid/wgs84/) { get; } | WGS 84 elipsoidi. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Eğer bu nesnenin tanımlayıcısı EPSG tanımlayıcısı ise kodunu döndürür. Aksi takdirde -1 döndürür. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bu tanımlanabilir nesnenin tanımlayıcısı. |
| [InverseFlattening](../../aspose.gis.spatialreferencing/ellipsoid/inverseflattening/) { get; } | Elipsoidin ters yassılaşması. Bu bir küre ise 0. |
| [IsSphere](../../aspose.gis.spatialreferencing/ellipsoid/issphere/) { get; } | Bu elipsoidin bir küre olup olmadığını algılar. |
| [IsValid](../../aspose.gis.spatialreferencing/ellipsoid/isvalid/) { get; } | Elipsoidin geçerli olup olmadığını algılar: yarı büyük ekseni 0'dan büyük olmalı ve ters yassılaşma pozitif ya da 0'a eşit olmalıdır. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Bu nesnenin adı. |
| [SemiMajorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semimajoraxis/) { get; } | Elipsoidin yarı büyük ekseni. |
| [SemiMinorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semiminoraxis/) { get; } | Elipsoidin yarı küçük ekseni. Bu bir küre ise yarı büyük eksene eşittir. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid) | İki elipsoidin eşdeğer olup olmadığını belirler. Elipsoid A, elipsoid B ile eşdeğer ise, aynı yarı büyük eksene ve ters yassılaşmaya sahiptirler. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid, Ellipsoid) | İki elipsoidin eşdeğer olup olmadığını belirler. Elipsoid A, elipsoid B ile eşdeğer ise, aynı yarı büyük eksene ve ters yassılaşmaya sahiptirler. |

### Ayrıca Bakınız

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


