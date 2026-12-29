---
title: "VectorMapLayer.ImportSldFromString"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode VectorMapLayer. Mengimpor gaya dari string Styled Layer Descriptor yang ditentukan"
type: docs
weight: 70
url: /id/net/aspose.gis.rendering/vectormaplayer/importsldfromstring/
---
## VectorMapLayer.ImportSldFromString method

Mengimpor gaya dari string Styled Layer Descriptor yang ditentukan.

```csharp
public void ImportSldFromString(string sld, SldImportOptions options = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| sld | String | Styled Layer Descriptor. |
| opsi | SldImportOptions | Opsi impor. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| XmlException | Terjadi kesalahan saat mengurai XML. |
| FormatException | Tidak ada gaya SLD yang ditemukan dalam XML. |

## Catatan

Metode ini menimpa nilai properti [`Symbolizer`](../symbolizer/).

### Lihat Juga

* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


