---
title: "Kelas ProjectedSpatialReferenceSystem"
type: docs
weight: 150
url: /id/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/
---

**Summary:** Projected SRS is a result of application a projection to geographic SRS.<br/>            A projected SRS can be two dimensional or three dimensional.<br/>            If projected SRS is three dimensional, then it is actually a compound SRS of two dimensional projected SRS and one dimensional vertical SRS.

**Module:** [aspose.gis.spatialreferencing](/psd/python-net/aspose.gis.spatialreferencing/)

**Full Name:** aspose.gis.spatialreferencing.ProjectedSpatialReferenceSystem

**Inheritance:** SpatialReferenceSystem

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Deskripsi** |
| :- | :- | :- | :- |
| angular_unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | r | Unit yang digunakan untuk nilai sudut dalam SRS ini dan untuk parameter sudut dari [ProjectedSpatialReferenceSystem.projection](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/).<br/>            Cocok dengan unit sudut dari [ProjectedSpatialReferenceSystem.base](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/). |
| as_compound | [CompoundSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem) | r | Mengembalikan SRS ini yang dikonversi ke [CompoundSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/).<br/>            Gunakan [SpatialReferenceSystem.is_compound](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) untuk mengetahui apakah konversi memungkinkan. |
| as_geocentric | [GeocentricSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem) | r | Mengembalikan SRS ini yang dikonversi ke [GeocentricSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem/).<br/>            Gunakan [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) untuk mengetahui apakah konversi memungkinkan. |
| as_geographic | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | Mengembalikan SRS ini yang dikonversi ke [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/).<br/>            Gunakan [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) untuk mengetahui apakah konversi memungkinkan. |
| as_local | [LocalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/localspatialreferencesystem) | r | Mengembalikan SRS ini yang dikonversi ke [LocalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/localspatialreferencesystem/).<br/>            Gunakan [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) untuk mengetahui apakah konversi memungkinkan. |
| as_projected | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | Kembalikan ini. |
| as_vertical | [VerticalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/verticalspatialreferencesystem) | r | Mengembalikan SRS ini yang dikonversi ke [VerticalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/verticalspatialreferencesystem/).<br/>            Gunakan [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) untuk mengetahui apakah konversi memungkinkan. |
| axises_order | [ProjectedAxisesOrder](/psd/python-net/aspose.gis.spatialreferencing/projectedaxisesorder) | r | Urutan sumbu dalam SRS ini.<br/>            Jika SRS ini tidak valid dan memiliki arah sumbu yang salah, [ProjectedAxisesOrder.INVALID](/psd/python-net/aspose.gis.spatialreferencing/projectedaxisesorder/) dikembalikan. |
| base | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | SRS Geografis yang mana [ProjectedSpatialReferenceSystem.projection](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/) diterapkan untuk mendapatkan SRS ini. |
| dimensions_count | int | r | Mengembalikan jumlah dimensi dalam SRS ini. Untuk SRS terproyeksi ini dapat berupa:<br/>            dua - jika ini adalah SRS terproyeksi tunggal.<br/>            tiga - jika ini adalah SRS gabungan, yang terdiri dari SRS tunggal, dua dimensi, terproyeksi dan SRS vertikal, yang menambahkan dimensi ketiga. |
| epsg_code | int | r | Jika pengenal objek ini adalah pengenal EPSG - kembalikan kodenya. Jika tidak - kembalikan -1. |
| etrs89 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | ETRS 89 (EPSG:4258) sistem referensi spasial. |
| etrs_89_lambert_azimuthal_equal_area [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | ETRS 89 / ETRS Lambert Azimuthal Equal Area (EPSG:3035) sistem referensi spasial. |
| etrs_89_lambert_conformal_conic [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | ETRS 89 / Lambert Conformal Conic (EPSG:3034) sistem referensi spasial. |
| geographic_datum | [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum) | r | Mengembalikan datum geografis dari SRS ini. |
| has_geographic_datum | bool | r | Mengembalikan true, karena SRS terproyeksi selalu memiliki meridian utama. |
| has_prime_meridian | bool | r | Mengembalikan true, karena SRS terproyeksi selalu memiliki meridian utama. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | r | Pengenal objek yang dapat diidentifikasi ini. |
| is_compound | bool | r | Mengembalikan apakah SRS ini merupakan gabungan (union dari dua SRS).<br/>            Kombinasi SRS berikut dalam SRS gabungan dianggap valid:<br/>            Geographic SRS + Vertical SRS, dalam kasus ini tipe SRS gabungan akan menjadi [SpatialReferenceSystemType.GEOGRAPHIC](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/).<br/>            Projected SRS + Vertical SRS, dalam kasus ini tipe SRS gabungan akan menjadi [SpatialReferenceSystemType.PROJECTED](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/).<br/>            Jika kombinasi SRS berbeda, tipe SRS gabungan akan menjadi [SpatialReferenceSystemType.UNKNOWN](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/). |
| is_single | bool | r | Mengembalikan apakah SRS ini tunggal (bukan union dari dua SRS). |
| is_valid | bool | r | Sama dengan <see cref=\"M:Aspose.Gis.SpatialReferencing.SpatialReferenceSystem.Validate(string@)\" />, tetapi tidak mengembalikan pesan error. |
| linear_unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | r | Unit, yang digunakan untuk dimensi linier dalam SRS ini dan untuk parameter linier dari [ProjectedSpatialReferenceSystem.projection](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/). |
| nad83 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | NAD 83 (EPSG:4269) sistem referensi spasial. |
| nama | string | r | Nama objek ini. |
| osgb36 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | OSGB 36 (EPSG:4277) sistem referensi spasial. |
| osgb_36_british_national_grid [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | OSGB 36 / British National Grid (EPSG:27700) sistem referensi spasial. |
| prime_meridian | [PrimeMeridian](/psd/python-net/aspose.gis.spatialreferencing/primemeridian) | r | Mengembalikan meridian utama dari SRS ini. |
| projection | [Projection](/psd/python-net/aspose.gis.spatialreferencing/projection) | r | Proyeksi, yang diterapkan pada [ProjectedSpatialReferenceSystem.base](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/) untuk memperoleh SRS ini. |
| type | [SpatialReferenceSystemType](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype) | r | Mengembalikan [SpatialReferenceSystemType.PROJECTED](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/). |
| web_mercator [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | Web Mercator (EPSG:3857) sistem referensi spasial. |
| wgs72 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | WGS 72 (EPSG:4322) sistem referensi spasial. |
| wgs84 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | WGS 84 (EPSG:4326) sistem referensi spasial. |
## **Methods**
| **Name** | **Deskripsi** |
| :- | :- |
| [create_compound(name, head, tail, identifier)](#create_compound_name_head_tail_identifier_1) | Buat SRS gabungan. |
| [create_from_epsg(epsg)](#create_from_epsg_epsg_2) | Buat sistem referensi spasial berdasarkan kode EPSG yang ditentukan. |
| [create_from_wkt(wkt)](#create_from_wkt_wkt_3) | Membuat <c>SpatialReferenceSystem</c> baru berdasarkan string WKT (Well-Known Text). |
| [create_geocentric(parameters, identifier)](#create_geocentric_parameters_identifier_4) | Buat SRS geosentrik dari parameter khusus. |
| [create_geographic(parameters, identifier)](#create_geographic_parameters_identifier_5) | Buat SRS geografis dari parameter khusus. |
| [create_local(name, datum, unit, axises, identifier)](#create_local_name_datum_unit_axises_identifier_6) | Buat Sistem Referensi Spasial lokal. |
| [create_projected(parameters, identifier)](#create_projected_parameters_identifier_7) | Buat SRS proyeksi dari parameter khusus. |
| [create_transformation_to(target_srs)](#create_transformation_to_target_srs_8) | Membuat transformasi dari <c>SpatialReferenceSystem</c> ini ke <c>SpatialReferenceSystem</c> lain. |
| [create_vertical(name, vertical_datum, vertical_unit, vertical_axis, identifier)](#create_vertical_name_vertical_datum_vertical_unit_vertical_axis_identifier_9) | Buat SRS vertikal. |
| [export_to_wkt()](#export_to_wkt__10) | Mengembalikan representasi SRS ini sebagai string WKT.<br/>            String WKT hasil akan sesuai dengan spesifikasi OGC 01-009, biasanya disebut "WKT1". |
| [get_axis(dimension)](#get_axis_dimension_11) | Dapatkan [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis/) yang menggambarkan dimensi. |
| [get_unit(dimension)](#get_unit_dimension_12) | Dapatkan [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit/) dari dimensi. |
| [is_equivalent(other)](#is_equivalent_other_13) | Mendeteksi apakah SRS ini setara dengan SRS lain. [SpatialReferenceSystem.is_equivalent(srs1, srs2)](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/). |
| [is_equivalent(srs1, srs2)](#is_equivalent_srs1_srs2_14) | Menentukan apakah dua SRS setara.<br/>            Koordinat yang sama dari SRS setara menunjukkan tempat yang sama di Bumi.<br/>            Beberapa parameter dari SRS setara dapat berbeda, misalnya [IdentifiableObject.name](/psd/python-net/aspose.gis.spatialreferencing/identifiableobject/). |
| [try_create_from_epsg(epsg, value)](#try_create_from_epsg_epsg_value_15) | Buat sistem referensi spasial berdasarkan kode EPSG yang ditentukan. |
| [try_create_from_wkt(wkt, value)](#try_create_from_wkt_wkt_value_16) | Membuat <c>SpatialReferenceSystem</c> baru berdasarkan string WKT (Well-Known Text). |
| [try_create_transformation_to(target_srs, value)](#try_create_transformation_to_target_srs_value_17) | Membuat transformasi dari <c>SpatialReferenceSystem</c> ini ke <c>SpatialReferenceSystem</c> lain. |
| [validate(error_message)](#validate_error_message_18) | Tentukan apakah SRS ini valid. |


### Method: create_compound(name, head, tail, identifier)  [static] {#create_compound_name_head_tail_identifier_1}


```
 create_compound(name, head, tail, identifier) 
```

Buat SRS gabungan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| nama | string | Nama SRS baru. |
| head | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | SRS kepala dari SRS baru. |
| tail | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | SRS ekor dari SRS baru. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Pengidentifikasi, yang akan dilampirkan ke SRS. Menempelkan Pengidentifikasi tidak akan mengubah parameter SRS lainnya.<br/>            Terserah Anda untuk memastikan konsistensi antara pengidentifikasi dan parameter SRS. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [CompoundSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem) | SRS Komposit baru. |


### Method: create_from_epsg(epsg)  [static] {#create_from_epsg_epsg_2}


```
 create_from_epsg(epsg) 
```

Buat sistem referensi spasial berdasarkan kode EPSG yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| epsg | int | Kode EPSG dari sistem referensi spasial. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Sistem referensi spasial baru dengan kode EPSG yang ditentukan. |


### Method: create_from_wkt(wkt)  [static] {#create_from_wkt_wkt_3}


```
 create_from_wkt(wkt) 
```

Membuat <c>SpatialReferenceSystem</c> baru berdasarkan string WKT (Well-Known Text).

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| wkt | string | String WKT. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | <c>SpatialReferenceSystem</c> baru. |


### Method: create_geocentric(parameters, identifier)  [static] {#create_geocentric_parameters_identifier_4}


```
 create_geocentric(parameters, identifier) 
```

Buat SRS geosentrik dari parameter khusus.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| parameters | [GeocentricSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters) | Parameter untuk dibuat dari. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Pengidentifikasi, yang akan dilampirkan ke SRS. Menempelkan Pengidentifikasi tidak akan mengubah parameter SRS lainnya.<br/>            Terserah Anda untuk memastikan konsistensi antara pengidentifikasi dan parameter SRS. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [GeocentricSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem) | SRS Geosentrik baru. |


### Method: create_geographic(parameters, identifier)  [static] {#create_geographic_parameters_identifier_5}


```
 create_geographic(parameters, identifier) 
```

Buat SRS geografis dari parameter khusus.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| parameters | [GeographicSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystemparameters) | Parameter untuk dibuat dari. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Pengidentifikasi, yang akan dilampirkan ke SRS. Menempelkan Pengidentifikasi tidak akan mengubah parameter SRS lainnya.<br/>            Terserah Anda untuk memastikan konsistensi antara pengidentifikasi dan parameter SRS. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | SRS Geografis Baru. |


### Method: create_local(name, datum, unit, axises, identifier)  [static] {#create_local_name_datum_unit_axises_identifier_6}


```
 create_local(name, datum, unit, axises, identifier) 
```

Buat Sistem Referensi Spasial lokal.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| nama | string | Nama Sistem Referensi Spasial. |
| datum | [LocalDatum](/psd/python-net/aspose.gis.spatialreferencing/localdatum) | Datum yang akan digunakan dalam SRS. |
| unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | Unit yang akan digunakan dalam SRS. |
| sumbu | System.Collections.Generic.ICollection<Axis> | Sumbu yang akan digunakan dalam SRS. Harus tidak kosong |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Pengidentifikasi, yang akan dilampirkan ke SRS. Menempelkan Pengidentifikasi tidak akan mengubah parameter SRS lainnya.<br/>            Terserah Anda untuk memastikan konsistensi antara pengidentifikasi dan parameter SRS. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [LocalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/localspatialreferencesystem) | Sistem Referensi Spasial Lokal Baru. |


### Method: create_projected(parameters, identifier)  [static] {#create_projected_parameters_identifier_7}


```
 create_projected(parameters, identifier) 
```

Buat SRS proyeksi dari parameter khusus.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| parameters | [ProjectedSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters) | Parameter untuk dibuat dari. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Pengidentifikasi, yang akan dilampirkan ke SRS. Menempelkan Pengidentifikasi tidak akan mengubah parameter SRS lainnya.<br/>            Terserah Anda untuk memastikan konsistensi antara pengidentifikasi dan parameter SRS. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | SRS Proyeksi Baru. |


### Method: create_transformation_to(target_srs) {#create_transformation_to_target_srs_8}


```
 create_transformation_to(target_srs) 
```

Membuat transformasi dari <c>SpatialReferenceSystem</c> ini ke <c>SpatialReferenceSystem</c> lain.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| target_srs | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Lainnya <c>SpatialReferenceSystem</c>. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [SpatialReferenceSystemTransformation](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation) | Transformasi dari <c>SpatialReferenceSystem</c> ini ke <c>SpatialReferenceSystem</c> lain. |


### Method: create_vertical(name, vertical_datum, vertical_unit, vertical_axis, identifier)  [static] {#create_vertical_name_vertical_datum_vertical_unit_vertical_axis_identifier_9}


```
 create_vertical(name, vertical_datum, vertical_unit, vertical_axis, identifier) 
```

Buat SRS vertikal.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| nama | string | Nama SRS. Jika <see langword=\"null\" />. |
| vertical_datum | [VerticalDatum](/psd/python-net/aspose.gis.spatialreferencing/verticaldatum) | Datum yang akan digunakan dalam SRS. |
| vertical_unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | Unit yang akan digunakan dalam SRS. Jika <see langword=\"null\" />, [Unit.meter](/psd/python-net/aspose.gis.spatialreferencing/unit/) akan digunakan. |
| vertical_axis | [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis) | Sumbu dengan arah \"up\" atau \"down\", yang akan digunakan dalam SRS. Jika <see langword=\"null\" />, sumbu dengan arah up akan digunakan. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Pengidentifikasi, yang akan dilampirkan ke SRS. Menempelkan Pengidentifikasi tidak akan mengubah parameter SRS lainnya.<br/>            Terserah Anda untuk memastikan konsistensi antara pengidentifikasi dan parameter SRS. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [VerticalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/verticalspatialreferencesystem) | SRS Vertikal Baru. |


### Method: export_to_wkt() {#export_to_wkt__10}


```
 export_to_wkt() 
```

Mengembalikan representasi SRS ini sebagai string WKT.<br/>            String WKT hasil akan sesuai dengan spesifikasi OGC 01-009, biasanya disebut "WKT1".

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| string | Representasi WKT dari SRS ini. |


### Method: get_axis(dimension) {#get_axis_dimension_11}


```
 get_axis(dimension) 
```

Dapatkan [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis/) yang menggambarkan dimensi.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| dimensi | int | Jumlah dimensi. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis) | Sumbu yang menggambarkan dimensi. |


### Method: get_unit(dimension) {#get_unit_dimension_12}


```
 get_unit(dimension) 
```

Dapatkan [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit/) dari dimensi.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| dimensi | int | Jumlah dimensi. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | Unit dimensi. |


### Method: is_equivalent(other) {#is_equivalent_other_13}


```
 is_equivalent(other) 
```

Mendeteksi apakah SRS ini setara dengan SRS lain. [SpatialReferenceSystem.is_equivalent(srs1, srs2)](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/).

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | SRS lain. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | nilai bool, yang menunjukkan apakah SRS ini setara dengan SRS lain. |


### Method: is_equivalent(srs1, srs2)  [static] {#is_equivalent_srs1_srs2_14}


```
 is_equivalent(srs1, srs2) 
```

Menentukan apakah dua SRS setara.<br/>            Koordinat yang sama dari SRS setara menunjukkan tempat yang sama di Bumi.<br/>            Beberapa parameter dari SRS setara dapat berbeda, misalnya [IdentifiableObject.name](/psd/python-net/aspose.gis.spatialreferencing/identifiableobject/).

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| srs1 | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | SRS pertama. |
| srs2 | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | SRS kedua. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | nilai bool, yang menunjukkan apakah dua SRS setara. |


### Method: try_create_from_epsg(epsg, value)  [static] {#try_create_from_epsg_epsg_value_15}


```
 try_create_from_epsg(epsg, value) 
```

Buat sistem referensi spasial berdasarkan kode EPSG yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| epsg | int | Kode EPSG dari sistem referensi spasial. |
| value | [SpatialReferenceSystem[]](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Ketika metode ini mengembalikan <see langword=\"true\" />, berisi sebuah SRS dengan kode EPSG yang ditentukan; sebaliknya,<br/>            berisi <see langword=\"null\" />. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword=\"true\" /> jika kode EPSG yang ditentukan dikenal dan SRS telah dibuat; <see langword=\"false\" /> sebaliknya. |


### Method: try_create_from_wkt(wkt, value)  [static] {#try_create_from_wkt_wkt_value_16}


```
 try_create_from_wkt(wkt, value) 
```

Membuat <c>SpatialReferenceSystem</c> baru berdasarkan string WKT (Well-Known Text).

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| wkt | string | String WKT. |
| value | [SpatialReferenceSystem[]](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Ketika metode ini mengembalikan <see langword=\"true\" />, berisi sebuah SRS yang dibuat dari WKT; sebaliknya,<br/>            berisi <see langword=\"null\" />. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword=\"true\" /> jika SRS berhasil dibuat; <see langword=\"false\" /> sebaliknya. |


### Method: try_create_transformation_to(target_srs, value) {#try_create_transformation_to_target_srs_value_17}


```
 try_create_transformation_to(target_srs, value) 
```

Membuat transformasi dari <c>SpatialReferenceSystem</c> ini ke <c>SpatialReferenceSystem</c> lain.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| target_srs | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Lainnya <c>SpatialReferenceSystem</c>. |
| value | [SpatialReferenceSystemTransformation[]](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation) | Ketika metode ini mengembalikan <see langword=\"true\" />, berisi sebuah transformasi; sebaliknya, berisi <see langword=\"null\" />. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | Transformasi dari <c>SpatialReferenceSystem</c> ini ke <c>SpatialReferenceSystem</c> lain. |


### Method: validate(error_message) {#validate_error_message_18}


```
 validate(error_message) 
```

Tentukan apakah SRS ini valid.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| pesan_kesalahan | String | Jika metode mengembalikan <see langword=\"false\" />, maka ini adalah deskripsi ketidakvalidan. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword=\"true\" /> jika SRS valid, <see langword=\"false\" /> sebaliknya. |


