---
title: "Kelas LayeredSymbolizer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer kelas. Sebuah symbolizer yang merender beberapa symbolizer lainnya."
type: docs
weight: 4280
url: /id/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

Sebuah simbolizer yang merender beberapa simbolizer lainnya.

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | Membuat instance baru. |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | Membuat instance baru. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | Mendapatkan jumlah symbolizer. |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | Mendapatkan symbolizer pada indeks yang ditentukan. |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | Menentukan urutan rendering. ByFeatures - merender semua symbolizer untuk fitur, kemudian melanjutkan ke fitur berikutnya. ByLayers - merender semua fitur dengan symbolizer, kemudian melanjutkan ke symbolizer berikutnya. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | Menambahkan symbolizer yang ditentukan. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | Mengembalikan enumerator yang mengiterasi koleksi. |

### Lihat Juga

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


