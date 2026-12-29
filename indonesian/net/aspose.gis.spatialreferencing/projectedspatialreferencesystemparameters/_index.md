---
title: "Kelas ProjectedSpatialReferenceSystemParameters"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystemParameters. Parameter untuk membuat SRS terproyeksi. Beberapa parameter memiliki nilai default. Beberapa parameter memiliki nilai default yang wajar sehingga Anda tidak perlu hanya menetapkannya. Jika Anda menetapkan null ke parameter tersebut, nilai default akan digunakan. ProjectionMethodName dan Base tidak memiliki nilai default, Anda harus menetapkan nilai non null ke properti ini."
type: docs
weight: 4680
url: /id/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/
---
## ProjectedSpatialReferenceSystemParameters class

Parameter untuk membuat SRS terproyeksi. Beberapa parameter memiliki nilai default. Beberapa parameter memiliki nilai default yang wajar, sehingga Anda tidak perlu hanya menetapkannya. Jika Anda menetapkan `null` ke parameter tersebut, nilai default akan digunakan. [`ProjectionMethodName`](./projectionmethodname/) dan [`Base`](./base/) tidak memiliki nilai default - Anda harus menetapkan nilai non `null` ke properti ini.

```csharp
public class ProjectedSpatialReferenceSystemParameters
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [ProjectedSpatialReferenceSystemParameters](projectedspatialreferencesystemparameters/)() | Membuat instance baru. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/axisesorder/) { get; set; } | Urutan sumbu. Default ke XY. |
| [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) { get; set; } | SRS geografis dasar (SRS tempat proyeksi diterapkan). Anda HARUS mengatur properti ini ke nilai bukan `null` untuk membuat SRS yang valid, properti ini tidak memiliki nilai default. |
| [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/linearunit/) { get; set; } | Satuan yang akan digunakan dalam SRS ini. Default adalah [`Meter`](../unit/meter/). |
| [Name](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/name/) { get; set; } | Nama SRS terproyeksi. Default adalah "Unnamed". |
| [ProjectionMethodIdentifier](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodidentifier/) { get; set; } | Pengidentifikasi metode proyeksi. Tidak ada nilai default, Anda dapat mengatur parameter ini ke nilai bukan `null`, jika Anda ingin melampirkan pengidentifikasi ke proyeksi. Jika Anda melakukannya - terserah Anda untuk memastikan bahwa pengidentifikasi konsisten dengan nama metode proyeksi (nama metode proyeksi tidak akan berubah ketika Anda mengatur properti ini). |
| [ProjectionMethodName](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) { get; set; } | Nama metode proyeksi. Tidak ada nilai default dan Anda HARUS mengatur parameter ini ke nilai bukan `null`, karena SRS terproyeksi tanpa nama proyeksi tidak berguna. |
| [XAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/xaxis/) { get; set; } | Sumbu yang menggambarkan dimensi X (horizontal). Default ke sumbu dengan arah timur. |
| [YAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/yaxis/) { get; set; } | Sumbu yang menggambarkan dimensi Y (vertikal). Default ke sumbu dengan arah utara. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [AddProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/)(string, double) | Menambahkan parameter proyeksi ke SRS ini. Jika parameter dengan nama tersebut sudah ditambahkan - perbarui. |
| [GetProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/getprojectionparameter/)(string) | Mendapatkan parameter proyeksi dengan nama yang ditentukan. |

### Lihat Juga

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


