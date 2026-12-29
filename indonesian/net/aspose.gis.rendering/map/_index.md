---
title: "Kelas Map"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Rendering.Map. Map adalah kumpulan lapisan yang dapat dirender di atas satu sama lain melalui Renderer."
type: docs
weight: 4170
url: /id/net/aspose.gis.rendering/map/
---
## Map class

Map adalah kumpulan lapisan yang dapat dirender di atas satu sama lain melalui [`Renderer`](../renderer/).

```csharp
public class Map : IDisposable, IReadOnlyList<MapLayer>
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [Map](map/#constructor)() | Membuat instance baru dari kelas `Map`. |
| [Map](map/#constructor_1)(Measurement, Measurement) | Membuat instance baru dari kelas `Map`. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [BackgroundColor](../../aspose.gis.rendering/map/backgroundcolor/) { get; set; } | Warna latar belakang peta. Defaultnya Transparan. |
| [Count](../../aspose.gis.rendering/map/count/) { get; } | Mendapatkan jumlah lapisan dalam peta. |
| [Extent](../../aspose.gis.rendering/map/extent/) { get; set; } | Menentukan batas peta yang akan dirender. Jika disetel ke `null`, ekstensi dihitung selama rendering untuk menyertakan semua geometri di semua lapisan. |
| [Height](../../aspose.gis.rendering/map/height/) { get; set; } | Tinggi visual peta. |
| [Item](../../aspose.gis.rendering/map/item/) { get; } | Mendapatkan lapisan pada indeks yang ditentukan. |
| [Padding](../../aspose.gis.rendering/map/padding/) { get; set; } | Menentukan padding untuk ditambahkan ke ekstensi. |
| [Resolution](../../aspose.gis.rendering/map/resolution/) { get; set; } | Resolusi yang akan digunakan untuk merender peta ini dan untuk mengonversi antara [`Measurement`](../measurement/). Defaultnya 96. |
| [SpatialReferenceSystem](../../aspose.gis.rendering/map/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](./spatialreferencesystem/) dari peta. |
| [Width](../../aspose.gis.rendering/map/width/) { get; set; } | Lebar visual peta. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [Add](../../aspose.gis.rendering/map/add/#add)(FeaturesSequence) | Membuat dan menambahkan sebuah [`VectorMapLayer`](../vectormaplayer/) ke peta. Lapisan dirender dalam urutan penambahan. |
| [Add](../../aspose.gis.rendering/map/add/#add_4)(MapLayer) | Menambahkan lapisan ke peta. Lapisan dirender dalam urutan penambahan. |
| [Add](../../aspose.gis.rendering/map/add/#add_1)(FeaturesSequence, VectorSymbolizer) | Membuat dan menambahkan sebuah [`VectorMapLayer`](../vectormaplayer/) ke peta. Lapisan dirender dalam urutan penambahan. |
| [Add](../../aspose.gis.rendering/map/add/#add_8)(VectorLayer, bool) | Membuat sebuah [`VectorMapLayer`](../vectormaplayer/) dengan simbolizer default dan menambahkannya ke peta. Lapisan dirender dalam urutan penambahan. |
| [Add](../../aspose.gis.rendering/map/add/#add_2)(FeaturesSequence, VectorSymbolizer, Labeling) | Membuat dan menambahkan sebuah [`VectorMapLayer`](../vectormaplayer/) ke peta. Lapisan dirender dalam urutan penambahan. |
| [Add](../../aspose.gis.rendering/map/add/#add_3)(RasterLayer, RasterColorizer, bool) | Membuat sebuah [`RasterMapLayer`](../rastermaplayer/) dengan pewarna default dan menambahkannya ke peta. |
| [Add](../../aspose.gis.rendering/map/add/#add_7)(VectorLayer, VectorSymbolizer, bool) | Membuat dan menambahkan sebuah [`VectorMapLayer`](../vectormaplayer/) ke peta. Lapisan dirender dalam urutan penambahan. |
| [Add](../../aspose.gis.rendering/map/add/#add_6)(VectorLayer, VectorSymbolizer, Labeling, bool) | Membuat dan menambahkan sebuah [`VectorMapLayer`](../vectormaplayer/) ke peta. Lapisan dirender dalam urutan penambahan. |
| [Add](../../aspose.gis.rendering/map/add/#add_5)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Membuat dan menambahkan sebuah [`VectorMapLayer`](../vectormaplayer/) ke peta. Lapisan dirender dalam urutan penambahan. |
| [Dispose](../../aspose.gis.rendering/map/dispose/)() | Membuang sumber daya. |
| [GetEnumerator](../../aspose.gis.rendering/map/getenumerator/)() | Mengembalikan enumerator yang mengiterasi lapisan-lapisan dalam peta. |
| [Render](../../aspose.gis.rendering/map/render/#render)(AbstractPath, Renderer) | Merender peta ke dalam sebuah file. |
| [Render](../../aspose.gis.rendering/map/render/#render_1)(string, Renderer) | Merender peta ke dalam sebuah file. |

### Lihat Juga

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


