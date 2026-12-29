---
title: "FileDriver.CreateLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode FileDriver. Membuat lapisan dan membukanya untuk menambahkan."
type: docs
weight: 60
url: /id/net/aspose.gis/filedriver/createlayer/
---
## CreateLayer(string) {#createlayer_4}

Membuat lapisan dan membukanya untuk menambahkan.

```csharp
public VectorLayer CreateLayer(string path)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan menulis fitur ke file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuat lapisan vektor (lihat [`CanCreateLayers`](../cancreatelayers/)). |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath) {#createlayer}

Membuat lapisan dan membukanya untuk menambahkan.

```csharp
public VectorLayer CreateLayer(AbstractPath path)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan menulis fitur ke file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuat lapisan vektor (lihat [`CanCreateLayers`](../cancreatelayers/)). |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions) {#createlayer_5}

Membuat lapisan dan membukanya untuk menambahkan.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| opsi | DriverOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| [GisException](../../gisexception/) | Kesalahan menulis fitur ke file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuat lapisan vektor (lihat [`CanCreateLayers`](../cancreatelayers/)). |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions) {#createlayer_1}

Membuat lapisan dan membukanya untuk menambahkan.

```csharp
public VectorLayer CreateLayer(AbstractPath path, DriverOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| opsi | DriverOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| [GisException](../../gisexception/) | Kesalahan menulis fitur ke file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuat lapisan vektor (lihat [`CanCreateLayers`](../cancreatelayers/)). |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_7}

Membuat lapisan dan membukanya untuk menambahkan.

```csharp
public VectorLayer CreateLayer(string path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan menulis fitur ke file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Sistem referensi spasial tidak didukung oleh driver. Gunakan [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) untuk memeriksa apakah sistem referensi spasial didukung. |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, SpatialReferenceSystem) {#createlayer_3}

Membuat lapisan dan membukanya untuk menambahkan.

```csharp
public VectorLayer CreateLayer(AbstractPath path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan menulis fitur ke file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Sistem referensi spasial tidak didukung oleh driver. Gunakan [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) untuk memeriksa apakah sistem referensi spasial didukung. |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_6}

Membuat lapisan dan membukanya untuk menambahkan.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| opsi | DriverOptions | Opsi khusus driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| [GisException](../../gisexception/) | Kesalahan menulis fitur ke file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Sistem referensi spasial tidak didukung oleh driver. Gunakan [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) untuk memeriksa apakah sistem referensi spasial didukung. |
| NotSupportedException | Driver tidak dapat membuat lapisan vektor (lihat [`CanCreateLayers`](../cancreatelayers/)). |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Membuat lapisan dan membukanya untuk menambahkan.

```csharp
public abstract VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| opsi | DriverOptions | Opsi khusus driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| [GisException](../../gisexception/) | Kesalahan menulis fitur ke file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Sistem referensi spasial tidak didukung oleh driver. Gunakan [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) untuk memeriksa apakah sistem referensi spasial didukung. |
| NotSupportedException | Driver tidak dapat membuat lapisan vektor (lihat [`CanCreateLayers`](../cancreatelayers/)). |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


