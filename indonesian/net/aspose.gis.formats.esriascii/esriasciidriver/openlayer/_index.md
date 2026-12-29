---
title: "EsriAsciiDriver.OpenLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode EsriAsciiDriver. Membuka lapisan untuk membaca"
type: docs
weight: 20
url: /id/net/aspose.gis.formats.esriascii/esriasciidriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_2}

Membuka lapisan untuk dibaca.

```csharp
public override RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| opsi | RasterDriverOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka lapisan raster (lihat [`CanOpenLayers`](../canopenlayers/)). |

### Lihat Juga

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [RasterDriverOptions](../../../aspose.gis/rasterdriveroptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, EsriAsciiOptions) {#openlayer_4}

Membuka lapisan untuk membaca.

```csharp
public RasterLayer OpenLayer(string path, EsriAsciiOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| opsi | EsriAsciiOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Lihat Juga

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, EsriAsciiOptions) {#openlayer_1}

Membuka lapisan untuk membaca.

```csharp
public RasterLayer OpenLayer(AbstractPath path, EsriAsciiOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| opsi | EsriAsciiOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Lihat Juga

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)


