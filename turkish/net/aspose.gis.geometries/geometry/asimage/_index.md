---
title: "Geometry.AsImage"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometrinin bir görüntü temsiline dışa aktarılması."
type: docs
weight: 120
url: /tr/net/aspose.gis.geometries/geometry/asimage/
---
## AsImage(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_1}

Bu geometriyi bir görüntü temsiline dışa aktarır.

```csharp
public void AsImage(AbstractPath outputPath, Measurement width, Measurement height, 
    Renderer renderer, VectorSymbolizer symbolizer = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| outputPath | AbstractPath | Çıktı görüntüsünün yolu. |
| width | Measurement | Haritanın genişliği. |
| height | Measurement | Haritanın yüksekliği. |
| renderer | Renderer | Kullanılacak Renderer. |
| symbolizer | VectorSymbolizer | Renderleme için kullanılacak bir sembolleyici. `null` ise, varsayılan sembolleyici kullanılır. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Herhangi bir argüman `null`. |
| IOException | Bir G/Ç hatası oluştu. |
| [GisException](../../../aspose.gis/gisexception/) | GIS verileri işlenirken veya okunurken bir hata oluştu. |
| ArgumentException | Genişlik veya yükseklik birimi !:Unit.MapUnits'dir. |
| ArgumentOutOfRangeException | Genişlik veya yükseklik negatif ya da sıfırdır. |

### Ayrıca Bakınız

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(string, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_2}

Bu geometriyi bir görüntü temsiline dışa aktarır.

```csharp
public void AsImage(string outputPath, Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| outputPath | String | Çıktı görüntüsünün yolu. |
| width | Measurement | Haritanın genişliği. |
| height | Measurement | Haritanın yüksekliği. |
| renderer | Renderer | Kullanılacak Renderer. |
| symbolizer | VectorSymbolizer | Renderleme için kullanılacak bir sembolleyici. `null` ise, varsayılan sembolleyici kullanılır. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Herhangi bir argüman `null`. |
| IOException | Bir G/Ç hatası oluştu. |
| [GisException](../../../aspose.gis/gisexception/) | GIS verileri işlenirken veya okunurken bir hata oluştu. |
| ArgumentException | Genişlik veya yükseklik birimi !:Unit.MapUnits'dir. |
| ArgumentOutOfRangeException | Genişlik veya yükseklik negatif ya da sıfırdır. |

### Ayrıca Bakınız

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage}

Bu geometriyi bir görüntü temsiline dışa aktarır.

```csharp
public Stream AsImage(Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| width | Measurement | Haritanın genişliği. |
| height | Measurement | Haritanın yüksekliği. |
| renderer | Renderer | Kullanılacak Renderer. |
| symbolizer | VectorSymbolizer | Renderleme için kullanılacak bir sembolleyici. `null` ise, varsayılan sembolleyici kullanılır. |

### Dönüş Değeri

Görüntü akış olarak

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Herhangi bir argüman `null`. |
| IOException | Bir G/Ç hatası oluştu. |
| [GisException](../../../aspose.gis/gisexception/) | GIS verileri işlenirken veya okunurken bir hata oluştu. |
| ArgumentException | Genişlik veya yükseklik birimi !:Unit.MapUnits'dir. |
| ArgumentOutOfRangeException | Genişlik veya yükseklik negatif ya da sıfırdır. |

### Ayrıca Bakınız

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


