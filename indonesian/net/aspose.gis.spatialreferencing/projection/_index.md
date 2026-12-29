---
title: "Kelas Projection"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.SpatialReferencing.Projection. Mewakili metode proyeksi dengan parameter yang mengubah garis bujur dan lintang menjadi x y"
type: docs
weight: 4690
url: /id/net/aspose.gis.spatialreferencing/projection/
---
## Projection class

Mewakili metode proyeksi dengan parameter, yang mentransformasi (longitude, latitude) menjadi (x, y).

```csharp
public class Projection : IdentifiableObject
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [AngularParametersUnit](../../aspose.gis.spatialreferencing/projection/angularparametersunit/) { get; } | Unit yang digunakan untuk parameter sudut. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Jika pengidentifikasi objek ini adalah pengidentifikasi EPSG - kembalikan kodenya. Jika tidak - kembalikan -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Pengidentifikasi objek yang dapat diidentifikasi ini. |
| [LinearParametersUnit](../../aspose.gis.spatialreferencing/projection/linearparametersunit/) { get; } | Unit yang digunakan untuk parameter linier. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nama objek ini. |
| [ParametersNames](../../aspose.gis.spatialreferencing/projection/parametersnames/) { get; } | Mendapatkan koleksi enumerable dari nama-nama parameter yang diberikan ke proyeksi ini |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [GetParameterValue](../../aspose.gis.spatialreferencing/projection/getparametervalue/)(string, ParameterType) | Mendapatkan parameter dengan nama yang ditentukan dari proyeksi ini. |
| [IsEquivalent](../../aspose.gis.spatialreferencing/projection/isequivalent/)(Projection) | Menentukan apakah dua proyeksi setara. Proyeksi yang setara memetakan (longitude, latitude) ke (x, y) dengan cara yang sama. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |
| [TryGetParameterValue](../../aspose.gis.spatialreferencing/projection/trygetparametervalue/)(string, ParameterType) | Mendapatkan parameter dengan nama yang ditentukan dari proyeksi ini. Jika tidak ada parameter tersebut - mengembalikan `null`. |

### Lihat Juga

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


