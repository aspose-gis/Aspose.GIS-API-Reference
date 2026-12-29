---
title: "Geometry.AsImage"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Mengekspor geometri ini ke representasi gambar"
type: docs
weight: 120
url: /id/net/aspose.gis.geometries/geometry/asimage/
---
## AsImage(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_1}

Mengekspor geometri ini ke representasi gambar.

```csharp
public void AsImage(AbstractPath outputPath, Measurement width, Measurement height, 
    Renderer renderer, VectorSymbolizer symbolizer = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| outputPath | AbstractPath | Jalur ke gambar output. |
| width | Pengukuran | Lebar peta. |
| height | Pengukuran | Tinggi peta. |
| renderer | Renderer | Renderer yang akan digunakan. |
| symbolizer | VectorSymbolizer | Symbolizer yang digunakan untuk merender. Jika `null`, symbolizer default akan digunakan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Setiap argumen `null`. |
| IOException | Terjadi kesalahan I/O. |
| [GisException](../../../aspose.gis/gisexception/) | Terjadi kesalahan saat memproses atau membaca data GIS. |
| ArgumentException | Satuan lebar atau tinggi adalah !:Unit.MapUnits. |
| ArgumentOutOfRangeException | Lebar atau tinggi bernilai negatif atau nol. |

### Lihat Juga

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(string, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_2}

Mengekspor geometri ini ke representasi gambar.

```csharp
public void AsImage(string outputPath, Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| outputPath | String | Jalur ke gambar output. |
| width | Pengukuran | Lebar peta. |
| height | Pengukuran | Tinggi peta. |
| renderer | Renderer | Renderer yang akan digunakan. |
| symbolizer | VectorSymbolizer | Symbolizer yang digunakan untuk merender. Jika `null`, symbolizer default akan digunakan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Setiap argumen `null`. |
| IOException | Terjadi kesalahan I/O. |
| [GisException](../../../aspose.gis/gisexception/) | Terjadi kesalahan saat memproses atau membaca data GIS. |
| ArgumentException | Satuan lebar atau tinggi adalah !:Unit.MapUnits. |
| ArgumentOutOfRangeException | Lebar atau tinggi bernilai negatif atau nol. |

### Lihat Juga

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage}

Mengekspor geometri ini ke representasi gambar.

```csharp
public Stream AsImage(Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| width | Pengukuran | Lebar peta. |
| height | Pengukuran | Tinggi peta. |
| renderer | Renderer | Renderer yang akan digunakan. |
| symbolizer | VectorSymbolizer | Symbolizer yang digunakan untuk merender. Jika `null`, symbolizer default akan digunakan. |

### Nilai Kembali

Gambar sebagai aliran

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Setiap argumen `null`. |
| IOException | Terjadi kesalahan I/O. |
| [GisException](../../../aspose.gis/gisexception/) | Terjadi kesalahan saat memproses atau membaca data GIS. |
| ArgumentException | Satuan lebar atau tinggi adalah !:Unit.MapUnits. |
| ArgumentOutOfRangeException | Lebar atau tinggi bernilai negatif atau nol. |

### Lihat Juga

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


