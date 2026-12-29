---
title: "FileGdbDriver.OpenDataset"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode FileGdbDriver. Membuka dataset"
type: docs
weight: 80
url: /id/net/aspose.gis.formats.filegdb/filegdbdriver/opendataset/
---
## OpenDataset(string, FileGdbOptions) {#opendataset_5}

Membuka dataset.

```csharp
public Dataset OpenDataset(string path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Kesalahan membaca lapisan dari dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../canopendatasets/)). |

### Lihat Juga

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Membuka dataset.

```csharp
public override Dataset OpenDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Kesalahan membaca lapisan dari dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../canopendatasets/)). |

### Lihat Juga

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, FileGdbOptions) {#opendataset_2}

Membuka dataset.

```csharp
public Dataset OpenDataset(AbstractPath path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Kesalahan membaca lapisan dari dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../canopendatasets/)). |

### Lihat Juga

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


