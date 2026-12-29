---
title: "Aspose.Gis.SpatialReferencing"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Namespace Aspose.Gis.SpatialReferencing menyediakan kelas untuk bekerja dengan referensi spasial sistem referensi koordinat."
type: docs
weight: 750
url: /id/net/aspose.gis.spatialreferencing/
---
`Aspose.Gis.SpatialReferencing` namespace menyediakan kelas untuk bekerja dengan referensi spasial (sistem referensi koordinat).

## Kelas

| Kelas | Deskripsi |
| --- | --- |
| [Axis](./axis/) | Sebuah sumbu menggambarkan satu dimensi dari SRS. |
| [BursaWolfParameters](./bursawolfparameters/) | Kelas yang berisi parameter formula Bursa-Wolf untuk mentransformasi ke datum lain. |
| [CompoundSpatialReferenceSystem](./compoundspatialreferencesystem/) | SRS gabungan menggabungkan dua SRS dasar, yang tidak satupun dapat berupa gabungan. |
| [Ellipsoid](./ellipsoid/) | Ellipsoid mewakili sebuah ellipsoid, yang mendekati bentuk bumi. |
| [GeocentricSpatialReferenceSystem](./geocentricspatialreferencesystem/) | Geocentric SRS adalah SRS kartesian tiga dimensi dengan asal di pusat bumi. |
| [GeocentricSpatialReferenceSystemParameters](./geocentricspatialreferencesystemparameters/) | Parameter untuk membuat geocentric SRS. Parameter memiliki nilai default yang wajar, sehingga Anda hanya perlu menetapkan sebagian saja. Jika Anda menetapkan `null` ke parameter apa pun, nilai default akan digunakan. |
| [GeographicDatum](./geographicdatum/) | Datum geografis menghubungkan longitude dan latitude ke tempat tertentu di bumi. |
| [GeographicSpatialReferenceSystem](./geographicspatialreferencesystem/) | Geographic SRS adalah SRS yang berbasis pada longitude dan latitude. Geographic SRS dapat berupa dua dimensi atau tiga dimensi. Jika geographic SRS tiga dimensi, maka sebenarnya itu adalah SRS gabungan dari SRS dua dimensi dan SRS vertikal. |
| [GeographicSpatialReferenceSystemParameters](./geographicspatialreferencesystemparameters/) | Parameter untuk membuat geographic SRS. Parameter memiliki nilai default yang wajar, sehingga Anda hanya perlu menetapkan sebagian saja. Jika Anda menetapkan `null` ke parameter apa pun, nilai default akan digunakan. |
| [IdentifiableObject](./identifiableobject/) | Mewakili sebuah objek yang mungkin memiliki kode EPSG dan nama. |
| [Identifier](./identifier/) | Mewakili sebuah pengidentifikasi - referensi ke deskripsi eksternal dari sebuah objek. Jika Anda membuat SRS dari WKT, [`Identifier`](../aspose.gis.spatialreferencing/identifier/) sesuai dengan kata kunci "AUTHORITY". |
| [LocalDatum](./localdatum/) | Menunjukkan metode yang digunakan untuk pengukuran dalam sistem referensi spasial lokal. |
| [LocalSpatialReferenceSystem](./localspatialreferencesystem/) | SRS lokal terkait koordinat ke suatu objek, bukan bumi. |
| [PrimeMeridian](./primemeridian/) | PrimeMeridian mewakili meridian di mana longitude didefinisikan sebagai 0. |
| [ProjectedSpatialReferenceSystem](./projectedspatialreferencesystem/) | Projected SRS adalah hasil penerapan proyeksi pada Geographic SRS. Projected SRS dapat berupa dua dimensi atau tiga dimensi. Jika projected SRS tiga dimensi, maka sebenarnya itu adalah SRS gabungan dari Projected SRS dua dimensi dan SRS vertikal satu dimensi. |
| [ProjectedSpatialReferenceSystemParameters](./projectedspatialreferencesystemparameters/) | Parameter untuk membuat projected SRS. Beberapa parameter memiliki nilai default. Beberapa parameter memiliki nilai default yang wajar, sehingga Anda tidak perlu hanya menetapkan mereka. Jika Anda menetapkan `null` ke parameter tersebut, nilai default akan digunakan. [`ProjectionMethodName`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) dan [`Base`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) tidak memiliki nilai default - Anda harus menetapkan nilai non `null` untuk properti ini. |
| [Projection](./projection/) | Mewakili metode proyeksi dengan parameter, yang mentransformasi (longitude, latitude) menjadi (x, y). |
| [SpatialReferenceSystem](./spatialreferencesystem/) | Sistem referensi spasial memetakan koordinat ke tempat di Bumi. Ada berbagai jenis SRS, lihat [`Type`](../aspose.gis.spatialreferencing/spatialreferencesystem/type/). Lebih lagi, jika tipe SRS adalah Geographic atau Projected, SRS dapat berupa gabungan atau tunggal, lihat [`IsCompound`](../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/). |
| [SpatialReferenceSystemTransformation](./spatialreferencesystemtransformation/) | Transformasi sistem referensi spasial mentransformasi geometri dari sistem referensi spasial sumber ke sistem referensi spasial target. |
| [TransformationException](./transformationexception/) | Pengecualian transformasi dilemparkan ketika terjadi kesalahan selama transformasi koordinat atau selama pembuatan transformasi. |
| [Unit](./unit/) | Mewakili satuan pengukuran. |
| [VerticalDatum](./verticaldatum/) | Menunjukkan metode yang digunakan untuk pengukuran vertikal. |
| [VerticalSpatialReferenceSystem](./verticalspatialreferencesystem/) | SRS vertikal adalah SRS satu dimensi yang menggambarkan koordinat ketinggian. |
## Enumerasi

| Enumerasi | Deskripsi |
| --- | --- |
| [AxisDirection](./axisdirection/) | Arah sumbu menentukan arah di mana sumbu menunjuk. |
| [GeocentricAxisesOrder](./geocentricaxisesorder/) | Mewakili urutan sumbu dalam SRS geosentrik. |
| [GeographicAxisesOrder](./geographicaxisesorder/) | Mewakili urutan sumbu dalam SRS geografis. |
| [ParameterType](./parametertype/) | Menentukan jenis parameter dalam [`Projection`](../aspose.gis.spatialreferencing/projection/). |
| [ProjectedAxisesOrder](./projectedaxisesorder/) | Mewakili urutan sumbu dalam SRS geografis. |
| [SpatialReferenceSystemType](./spatialreferencesystemtype/) | Mewakili jenis sistem referensi spasial. |


