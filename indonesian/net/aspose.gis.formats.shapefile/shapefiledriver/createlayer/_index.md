---
title: "ShapefileDriver.CreateLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "ShapefileDriver metode. Membuat lapisan dan membukanya untuk menambahkan fitur baru"
type: docs
weight: 40
url: /id/net/aspose.gis.formats.shapefile/shapefiledriver/createlayer/
---
## CreateLayer(string, ShapefileOptions) {#createlayer_9}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

```csharp
public VectorLayer CreateLayer(string path, ShapefileOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| opsi | ShapefileOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Lapisan sudah ada. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, ShapefileOptions) {#createlayer_3}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

```csharp
public VectorLayer CreateLayer(AbstractPath path, ShapefileOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| opsi | ShapefileOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Lapisan sudah ada. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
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
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, ShapefileOptions, SpatialReferenceSystem) {#createlayer_4}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

```csharp
public VectorLayer CreateLayer(AbstractPath path, ShapefileOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| opsi | ShapefileOptions | Opsi khusus driver. |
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
* class [ShapefileOptions](../../shapefileoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)


