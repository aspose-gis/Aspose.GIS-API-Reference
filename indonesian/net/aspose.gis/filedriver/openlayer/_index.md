---
title: "FileDriver.OpenLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode FileDriver. Membuka lapisan untuk membaca."
type: docs
weight: 90
url: /id/net/aspose.gis/filedriver/openlayer/
---
## OpenLayer(string) {#openlayer_2}

Membuka lapisan untuk dibaca.

```csharp
public VectorLayer OpenLayer(string path)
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
| [GisException](../../gisexception/) | Kesalahan membaca fitur dari file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka lapisan vektor (lihat [`CanOpenLayers`](../canopenlayers/)). |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Membuka lapisan untuk dibaca.

```csharp
public VectorLayer OpenLayer(AbstractPath path)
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
| [GisException](../../gisexception/) | Kesalahan membaca fitur dari file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka lapisan vektor (lihat [`CanOpenLayers`](../canopenlayers/)). |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, DriverOptions) {#openlayer_3}

Membuka lapisan untuk dibaca.

```csharp
public VectorLayer OpenLayer(string path, DriverOptions options)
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
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan membaca fitur dari file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka lapisan vektor (lihat [`CanOpenLayers`](../canopenlayers/)). |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, DriverOptions) {#openlayer_1}

Membuka lapisan untuk dibaca.

```csharp
public abstract VectorLayer OpenLayer(AbstractPath path, DriverOptions options)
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
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan membaca fitur dari file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka lapisan vektor (lihat [`CanOpenLayers`](../canopenlayers/)). |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


