---
title: "VectorMapLayer.ImportSld"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode VectorMapLayer. Mengimpor gaya dari file Styled Layer Descriptor yang terletak pada jalur yang ditentukan"
type: docs
weight: 60
url: /id/net/aspose.gis.rendering/vectormaplayer/importsld/
---
## ImportSld(string, SldImportOptions) {#importsld_1}

Mengimpor gaya dari file Styled Layer Descriptor yang terletak pada jalur yang ditentukan.

```csharp
public void ImportSld(string path, SldImportOptions options = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file Styled Layer Descriptor. |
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

---

## ImportSld(AbstractPath, SldImportOptions) {#importsld}

Mengimpor gaya dari file Styled Layer Descriptor yang terletak pada jalur yang ditentukan.

```csharp
public void ImportSld(AbstractPath path, SldImportOptions options = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file Styled Layer Descriptor. |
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

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


