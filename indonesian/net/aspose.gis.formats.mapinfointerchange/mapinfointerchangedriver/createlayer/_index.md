---
title: "MapInfoInterchangeDriver.CreateLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode MapInfoInterchangeDriver. Membuat lapisan dan membukanya untuk menambahkan fitur baru"
type: docs
weight: 40
url: /id/net/aspose.gis.formats.mapinfointerchange/mapinfointerchangedriver/createlayer/
---
## CreateLayer(string, MapInfoInterchangeOptions) {#createlayer_7}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

```csharp
public VectorLayer CreateLayer(string path, MapInfoInterchangeOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| opsi | MapInfoInterchangeOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Lapisan sudah ada. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [MapInfoInterchangeOptions](../../mapinfointerchangeoptions/)
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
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
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, MapInfoInterchangeOptions, SpatialReferenceSystem) {#createlayer_8}

Membuat lapisan dan membukanya untuk menambahkan fitur baru.

```csharp
public VectorLayer CreateLayer(string path, MapInfoInterchangeOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| opsi | MapInfoInterchangeOptions | Opsi khusus driver. |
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
* class [MapInfoInterchangeOptions](../../mapinfointerchangeoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
* assembly [Aspose.GIS](../../../)


