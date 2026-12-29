---
title: "FileDriver.CreateDataset"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode FileDriver. Membuat dataset."
type: docs
weight: 50
url: /id/net/aspose.gis/filedriver/createdataset/
---
## CreateDataset(string) {#createdataset_2}

Membuat dataset.

```csharp
public Dataset CreateDataset(string path)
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
| [GisException](../../gisexception/) | Kesalahan membuat dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Dataset sudah ada. |

### Lihat Juga

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath) {#createdataset}

Membuat dataset.

```csharp
public Dataset CreateDataset(AbstractPath path)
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
| [GisException](../../gisexception/) | Kesalahan membuat dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Dataset sudah ada. |

### Lihat Juga

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(string, DriverOptions) {#createdataset_3}

Membuat dataset.

```csharp
public Dataset CreateDataset(string path, DriverOptions options)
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
| [GisException](../../gisexception/) | Kesalahan membuat dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Dataset sudah ada. |

### Lihat Juga

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Membuat dataset.

```csharp
public virtual Dataset CreateDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../gisexception/) | Kesalahan membuat dataset. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka dataset (lihat [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Dataset sudah ada. |

### Lihat Juga

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


