---
title: "FileGdbDriver.CreateDataset"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode FileGdbDriver. Membuat dataset"
type: docs
weight: 50
url: /id/net/aspose.gis.formats.filegdb/filegdbdriver/createdataset/
---
## CreateDataset(string, FileGdbOptions) {#createdataset_5}

Membuat dataset.

```csharp
public Dataset CreateDataset(string path, FileGdbOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke dataset. |
| opsi | FileGdbOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`Dataset`](../../../aspose.gis/dataset/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Kesalahan saat membaca dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Dataset sudah ada. |

### Lihat Juga

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Membuat dataset.

```csharp
public override Dataset CreateDataset(AbstractPath path, DriverOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke dataset. |
| opsi | DriverOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`Dataset`](../../../aspose.gis/dataset/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Kesalahan saat membaca dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Dataset sudah ada. |

### Lihat Juga

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, FileGdbOptions) {#createdataset_2}

Membuat dataset.

```csharp
public Dataset CreateDataset(AbstractPath path, FileGdbOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke dataset. |
| opsi | FileGdbOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`Dataset`](../../../aspose.gis/dataset/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Kesalahan saat membaca dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Dataset sudah ada. |

### Lihat Juga

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


