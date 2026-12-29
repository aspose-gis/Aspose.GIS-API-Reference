---
title: "VectorLayer.Create"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode VectorLayer. Membuat lapisan dan membukanya untuk menambahkan fitur baru"
type: docs
weight: 10
url: /id/net/aspose.gis/vectorlayer/create/
---
## Create(string, FileDriver) {#create_4}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

```csharp
public static VectorLayer Create(string path, FileDriver driver)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| driver | FileDriver | Driver yang akan digunakan. |

### Nilai Kembali

Lapisan hanya-tulis.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| [GisException](../../gisexception/) | Kesalahan menulis fitur ke file. |
| IOException | Terjadi kesalahan I/O. |

### Lihat Juga

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_5}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| driver | FileDriver | Driver yang akan digunakan. |
| opsi | DriverOptions | Opsi khusus driver. |

### Nilai Kembali

Lapisan hanya-tulis.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| [GisException](../../gisexception/) | Kesalahan menulis fitur ke file. |
| IOException | Terjadi kesalahan I/O. |

### Lihat Juga

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| driver | FileDriver | Driver yang akan digunakan. |

### Nilai Kembali

Lapisan hanya-tulis.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| [GisException](../../gisexception/) | Kesalahan menulis fitur ke file. |
| IOException | Terjadi kesalahan I/O. |

### Lihat Juga

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| driver | FileDriver | Driver yang akan digunakan. |
| opsi | DriverOptions | Opsi khusus driver. |

### Nilai Kembali

Lapisan hanya-tulis.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| [GisException](../../gisexception/) | Kesalahan menulis fitur ke file. |
| IOException | Terjadi kesalahan I/O. |

### Lihat Juga

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, SpatialReferenceSystem) {#create_7}

Membuat lapisan dan membukanya untuk menambahkan.

```csharp
public static VectorLayer Create(string path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| driver | FileDriver | Driver yang akan digunakan. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan membaca atau menulis fitur ke/dari file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Sistem referensi spasial tidak didukung oleh driver. Gunakan [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) untuk memeriksa apakah sistem referensi spasial didukung. |

### Lihat Juga

* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, SpatialReferenceSystem) {#create_3}

Membuat lapisan dan membukanya untuk menambahkan.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| driver | FileDriver | Driver yang akan digunakan. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan membaca atau menulis fitur ke/dari file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Sistem referensi spasial tidak didukung oleh driver. Gunakan [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) untuk memeriksa apakah sistem referensi spasial didukung. |

### Lihat Juga

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_6}

Membuat lapisan dan membukanya untuk menambahkan.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| driver | FileDriver | Driver yang akan digunakan. |
| opsi | DriverOptions | Opsi khusus driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| [GisException](../../gisexception/) | Kesalahan membaca atau menulis fitur ke/dari file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Sistem referensi spasial tidak didukung oleh driver. Gunakan [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) untuk memeriksa apakah sistem referensi spasial didukung. |

### Lihat Juga

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_2}

Membuat lapisan dan membukanya untuk menambahkan.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| driver | FileDriver | Driver yang akan digunakan. |
| opsi | DriverOptions | Opsi khusus driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| [GisException](../../gisexception/) | Kesalahan membaca atau menulis fitur ke/dari file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Sistem referensi spasial tidak didukung oleh driver. Gunakan [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) untuk memeriksa apakah sistem referensi spasial didukung. |

### Lihat Juga

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


