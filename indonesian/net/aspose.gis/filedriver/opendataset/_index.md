---
title: "FileDriver.OpenDataset"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode FileDriver. Membuka dataset"
type: docs
weight: 80
url: /id/net/aspose.gis/filedriver/opendataset/
---
## OpenDataset(string) {#opendataset_2}

Membuka dataset.

```csharp
public Dataset OpenDataset(string path)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke dataset. |

### Nilai Kembali

Sebuah instance dari [`Dataset`](../../dataset/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan saat membaca dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../canopendatasets/)). |

### Lihat Juga

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath) {#opendataset}

Membuka dataset.

```csharp
public Dataset OpenDataset(AbstractPath path)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke dataset. |

### Nilai Kembali

Sebuah instance dari [`Dataset`](../../dataset/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan saat membaca dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../canopendatasets/)). |

### Lihat Juga

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(string, DriverOptions) {#opendataset_3}

Membuka dataset.

```csharp
public Dataset OpenDataset(string path, DriverOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke dataset. |
| opsi | DriverOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`Dataset`](../../dataset/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan saat membaca dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../canopendatasets/)). |

### Lihat Juga

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Membuka dataset.

```csharp
public virtual Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke dataset. |
| opsi | DriverOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`Dataset`](../../dataset/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan saat membaca dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../canopendatasets/)). |

### Lihat Juga

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


