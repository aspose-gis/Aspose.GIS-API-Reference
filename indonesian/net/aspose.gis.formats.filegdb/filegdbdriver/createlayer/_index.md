---
title: "FileGdbDriver.CreateLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode FileGdbDriver. Membuat lapisan dan membukanya untuk menambahkan fitur baru"
type: docs
weight: 60
url: /id/net/aspose.gis.formats.filegdb/filegdbdriver/createlayer/
---
## CreateLayer(string, FileGdbOptions) {#createlayer_8}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

```csharp
public VectorLayer CreateLayer(string path, FileGdbOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| opsi | FileGdbOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Lapisan sudah ada. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, FileGdbOptions, SpatialReferenceSystem) {#createlayer_9}

Membuat lapisan dan membukanya untuk penambahan.

```csharp
public VectorLayer CreateLayer(string path, FileGdbOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| opsi | FileGdbOptions | Opsi khusus driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Lapisan sudah ada. |
| NotSupportedException | Sistem referensi spasial tidak didukung oleh driver. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FileGdbOptions](../../filegdboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Membuat lapisan dan membukanya untuk penambahan.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| opsi | DriverOptions | Opsi khusus driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Lapisan sudah ada. |
| NotSupportedException | Sistem referensi spasial tidak didukung oleh driver. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, FileGdbOptions, SpatialReferenceSystem) {#createlayer_3}

Membuat lapisan dan membukanya untuk penambahan.

```csharp
public VectorLayer CreateLayer(AbstractPath path, FileGdbOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| opsi | FileGdbOptions | Opsi khusus driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Lapisan sudah ada. |
| NotSupportedException | Sistem referensi spasial tidak didukung oleh driver. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


