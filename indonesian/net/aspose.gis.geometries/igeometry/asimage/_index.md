---
title: "IGeometry.AsImage"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Ekspor geometri ini ke representasi gambar"
type: docs
weight: 110
url: /id/net/aspose.gis.geometries/igeometry/asimage/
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
| ArgumentException | Unit lebar atau tinggi adalah !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Lebar atau tinggi bernilai negatif atau nol. |

### Lihat Juga

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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
| ArgumentException | Unit lebar atau tinggi adalah !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Lebar atau tinggi bernilai negatif atau nol. |

### Lihat Juga

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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
| ArgumentException | Unit lebar atau tinggi adalah !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Lebar atau tinggi bernilai negatif atau nol. |

### Lihat Juga

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


