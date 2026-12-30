---
title: "Sınıf Identifier"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing.Identifier sınıfı. Bir nesnenin dış tanımına referans olan bir tanımlayıcıyı temsil eder. WKT'den bir SRS oluşturursanız Identifier, AUTHORITY anahtar kelimesine karşılık gelir"
type: docs
weight: 4610
url: /tr/net/aspose.gis.spatialreferencing/identifier/
---
## Identifier class

Bir tanımlayıcıyı - bir nesnenin dış tanımına referansı - temsil eder. WKT'den bir SRS oluşturursanız, `Identifier` "AUTHORITY" anahtar kelimesine karşılık gelir.

```csharp
public class Identifier : IEquatable<Identifier>
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Identifier](identifier/)(string, string) | Yeni bir örnek oluştur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [AuthorityName](../../aspose.gis.spatialreferencing/identifier/authorityname/) { get; } | Bir yetkilinin verdiği [`AuthorityUniqueIdentifier`](./authorityuniqueidentifier/) adı. |
| [AuthorityUniqueIdentifier](../../aspose.gis.spatialreferencing/identifier/authorityuniqueidentifier/) { get; } | Bir nesneyi [`AuthorityName`](./authorityname/) içinde temsil etmenin benzersiz bir yolu. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [Epsg](../../aspose.gis.spatialreferencing/identifier/epsg/)(int) | Kod *epsgCode* ile EPSG tanımlayıcısını temsil eden yeni Identifier oluşturur. |
| [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals)(Identifier) | Geçerli nesnenin aynı türdeki başka bir nesneye eşit olup olmadığını gösterir. |
| override [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals_1)(object) | Belirtilen nesnenin geçerli nesneye eşit olup olmadığını belirler. |
| [GetEpsgCode](../../aspose.gis.spatialreferencing/identifier/getepsgcode/)() | Bu nesne geçerli bir EPSG tanımlayıcısını temsil ediyorsa (ör. - yetki adı "EPSG" ve yetki benzersiz tanımlayıcısı bir tamsayıdır) - onu döndür. Aksi takdirde -1 döndür. |
| override [GetHashCode](../../aspose.gis.spatialreferencing/identifier/gethashcode/)() | Varsayılan hash işlevi olarak hizmet verir. |
| [operator ==](../../aspose.gis.spatialreferencing/identifier/op_equality/) | == operatörünü uygular. |
| [operator !=](../../aspose.gis.spatialreferencing/identifier/op_inequality/) | != operatörünü uygular. |

## Örnekler

WGS 84 Uzamsal referans sistemi EPSG kodu 4326'ya sahiptir, bu yüzden bir tanımlayıcı içerebilir:

```csharp
new  {  = "EPSG",  = 4326 };
```

WGS 84 Elipsoidi EPSG kodu 7030'a sahiptir ve bir tanımlayıcı içerebilir:

```csharp
new  {  = "EPSG",  = 7030 };
```

### Ayrıca Bakınız

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


