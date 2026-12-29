---
title: "Kelas Ellipsoid"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.SpatialReferencing.Ellipsoid. Ellipsoid mewakili sebuah ellipsoid yang mendekati bumi"
type: docs
weight: 4520
url: /id/net/aspose.gis.spatialreferencing/ellipsoid/
---
## Ellipsoid class

Ellipsoid mewakili sebuah ellipsoid, yang mendekati bentuk bumi.

```csharp
public class Ellipsoid : IdentifiableObject
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [Ellipsoid](ellipsoid/)(string, double, double, Identifier) | Membuat Ellipsoid baru. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| static [Airy](../../aspose.gis.spatialreferencing/ellipsoid/airy/) { get; } | Ellipsoid Airy. |
| static [Grs80](../../aspose.gis.spatialreferencing/ellipsoid/grs80/) { get; } | Ellipsoid GRS 1980. |
| static [Wgs72](../../aspose.gis.spatialreferencing/ellipsoid/wgs72/) { get; } | Ellipsoid WGS 72. |
| static [Wgs84](../../aspose.gis.spatialreferencing/ellipsoid/wgs84/) { get; } | Ellipsoid WGS 84. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Jika pengidentifikasi objek ini adalah pengidentifikasi EPSG - kembalikan kodenya. Jika tidak - kembalikan -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Pengidentifikasi objek yang dapat diidentifikasi ini. |
| [InverseFlattening](../../aspose.gis.spatialreferencing/ellipsoid/inverseflattening/) { get; } | Flattening invers ellipsoid. 0 jika ini adalah bola. |
| [IsSphere](../../aspose.gis.spatialreferencing/ellipsoid/issphere/) { get; } | Mendeteksi apakah ellipsoid ini adalah bola. |
| [IsValid](../../aspose.gis.spatialreferencing/ellipsoid/isvalid/) { get; } | Mendeteksi apakah ellipsoid valid: sumbu semi mayornya lebih dari 0 dan flattening inversnya positif atau sama dengan 0. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nama objek ini. |
| [SemiMajorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semimajoraxis/) { get; } | Sumbu semi mayor ellipsoid. |
| [SemiMinorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semiminoraxis/) { get; } | Sumbu semi minor ellipsoid. Sama dengan sumbu semi mayor jika ini adalah bola. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid) | Menentukan apakah dua ellipsoid setara. Jika ellipsoid A setara dengan ellipsoid B, maka keduanya memiliki sumbu semi mayor dan flattening invers yang sama. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid, Ellipsoid) | Menentukan apakah dua ellipsoid setara. Jika ellipsoid A setara dengan ellipsoid B, maka keduanya memiliki sumbu semi mayor dan flattening invers yang sama. |

### Lihat Juga

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


