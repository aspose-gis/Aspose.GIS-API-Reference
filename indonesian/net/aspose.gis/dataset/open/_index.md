---
title: "Dataset.Open"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Dataset. Membuka dataset"
type: docs
weight: 20
url: /id/net/aspose.gis/dataset/open/
---
## Open(string, FileDriver) {#open_3}

Membuka dataset.

```csharp
public static Dataset Open(string path, FileDriver driver)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke dataset. |
| driver | FileDriver | Driver yang akan digunakan. |

### Nilai Kembali

Sebuah instance dari [`Dataset`](../).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan saat membaca dataset. |
| IOException | Terjadi kesalahan I/O. |

### Lihat Juga

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver) {#open}

Membuka dataset.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke dataset. |
| driver | FileDriver | Driver yang akan digunakan. |

### Nilai Kembali

Sebuah instance dari [`Dataset`](../).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan saat membaca dataset. |
| IOException | Terjadi kesalahan I/O. |

### Lihat Juga

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(string, FileDriver, DriverOptions) {#open_4}

Membuka dataset.

```csharp
public static Dataset Open(string path, FileDriver driver, DriverOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke dataset. |
| driver | FileDriver | Driver yang akan digunakan. |
| opsi | DriverOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`Dataset`](../).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan saat membaca dataset. |
| IOException | Terjadi kesalahan I/O. |

### Lihat Juga

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver, DriverOptions) {#open_1}

Membuka dataset.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke dataset. |
| driver | FileDriver | Driver yang akan digunakan. |
| opsi | DriverOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`Dataset`](../).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan saat membaca dataset. |
| IOException | Terjadi kesalahan I/O. |

### Lihat Juga

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(IDbConnection, DatabaseDriver) {#open_2}

Membuka dataset.

```csharp
public static Dataset Open(IDbConnection connection, DatabaseDriver driver)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| koneksi | IDbConnection | Koneksi terbuka ke basis data. |
| driver | DatabaseDriver | Driver yang akan digunakan. |

### Nilai Kembali

Sebuah instance dari [`Dataset`](../).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan saat membaca dataset. |
| IOException | Terjadi kesalahan I/O. |

### Lihat Juga

* class [DatabaseDriver](../../databasedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


