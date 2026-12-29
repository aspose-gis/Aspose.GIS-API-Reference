---
title: "CsvDriver.CreateLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode CsvDriver. Membuat lapisan dan membukanya untuk menambahkan fitur baru"
type: docs
weight: 50
url: /id/net/aspose.gis.formats.csv/csvdriver/createlayer/
---
## CreateLayer(string, CsvOptions) {#createlayer_9}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

```csharp
public VectorLayer CreateLayer(string path, CsvOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| opsi | CsvOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Lapisan sudah ada. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [CsvOptions](../../csvoptions/)
* class [CsvDriver](../)
* namespace [Aspose.Gis.Formats.Csv](../../csvdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, CsvOptions) {#createlayer_3}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

```csharp
public VectorLayer CreateLayer(AbstractPath path, CsvOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| opsi | CsvOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Lapisan sudah ada. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [CsvOptions](../../csvoptions/)
* class [CsvDriver](../)
* namespace [Aspose.Gis.Formats.Csv](../../csvdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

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

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [CsvDriver](../)
* namespace [Aspose.Gis.Formats.Csv](../../csvdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, CsvOptions, SpatialReferenceSystem) {#createlayer_4}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

```csharp
public VectorLayer CreateLayer(AbstractPath path, CsvOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| opsi | CsvOptions | Opsi khusus driver. |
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
* class [CsvOptions](../../csvoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [CsvDriver](../)
* namespace [Aspose.Gis.Formats.Csv](../../csvdriver/)
* assembly [Aspose.GIS](../../../)


