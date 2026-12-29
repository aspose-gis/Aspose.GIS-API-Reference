---
title: "Kelas GeographicDatum"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.SpatialReferencing.GeographicDatum. Datum geografis menghubungkan garis bujur dan lintang ke tempat tertentu di bumi"
type: docs
weight: 4570
url: /id/net/aspose.gis.spatialreferencing/geographicdatum/
---
## GeographicDatum class

Datum geografis menghubungkan longitude dan latitude ke tempat tertentu di bumi.

```csharp
public class GeographicDatum : IdentifiableObject
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [GeographicDatum](geographicdatum/)(string, Ellipsoid, BursaWolfParameters, Identifier) | Membuat instance baru. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| static [Etrs89](../../aspose.gis.spatialreferencing/geographicdatum/etrs89/) { get; } | Datum ETRS 89. |
| static [Nad83](../../aspose.gis.spatialreferencing/geographicdatum/nad83/) { get; } | Datum NAD 83. |
| static [Osgb36](../../aspose.gis.spatialreferencing/geographicdatum/osgb36/) { get; } | Datum OSGB 1936. |
| static [Wgs72](../../aspose.gis.spatialreferencing/geographicdatum/wgs72/) { get; } | Datum WGS 72. |
| static [Wgs84](../../aspose.gis.spatialreferencing/geographicdatum/wgs84/) { get; } | Datum WGS 84. |
| [Ellipsoid](../../aspose.gis.spatialreferencing/geographicdatum/ellipsoid/) { get; } | Elipsoid, digunakan dalam datum ini untuk mendekati Bumi. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Jika pengidentifikasi objek ini adalah pengidentifikasi EPSG - kembalikan kodenya. Jika tidak - kembalikan -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Pengidentifikasi objek yang dapat diidentifikasi ini. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nama objek ini. |
| [ToWgs84Parameters](../../aspose.gis.spatialreferencing/geographicdatum/towgs84parameters/) { get; } | BursaWolfParamters yang dapat digunakan untuk mengubah koordinat dalam datum ini menjadi koordinat dalam datum WGS84. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum) | Menentukan apakah dua datum setara. Koordinat yang sama dari datum yang setara menunjukkan tempat yang sama di Bumi. Beberapa parameter dari datum yang setara dapat berbeda, misalnya [`Name`](../identifiableobject/name/). |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum, GeographicDatum) | Menentukan apakah dua datum setara. Koordinat yang sama dari datum yang setara menunjukkan tempat yang sama di Bumi. Beberapa parameter dari datum yang setara dapat berbeda, misalnya [`Name`](../identifiableobject/name/). |

### Lihat Juga

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


