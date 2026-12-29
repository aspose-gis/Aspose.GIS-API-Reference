---
title: "Class SimpleLabeling"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Aspose.Gis.Rendering.Labelings.SimpleLabeling class. Pelabelan sederhana menempatkan label pada setiap fitur."
type: docs
weight: 4150
url: /id/net/aspose.gis.rendering.labelings/simplelabeling/
---
## SimpleLabeling class

Pelabelan sederhana menempatkan label pada setiap fitur.

```csharp
public class SimpleLabeling : Labeling
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [SimpleLabeling](simplelabeling/#constructor)() | Menginisialisasi instance baru dari kelas `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_1)(SimpleLabeling) | Menginisialisasi instance baru dari kelas `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_2)(string) | Menginisialisasi instance baru dari kelas `SimpleLabeling`. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [FeatureBasedConfiguration](../../aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/) { get; set; } | Callback yang digunakan untuk mengonfigurasi pelabelan ini sebelum menangani sebuah fitur. |
| [FontColor](../../aspose.gis.rendering.labelings/simplelabeling/fontcolor/) { get; set; } | Menentukan warna teks. |
| [FontFamily](../../aspose.gis.rendering.labelings/simplelabeling/fontfamily/) { get; set; } | Keluarga font yang digunakan untuk merender teks. Nilai default bergantung pada sistem. |
| [FontSize](../../aspose.gis.rendering.labelings/simplelabeling/fontsize/) { get; set; } | Ukuran teks. |
| [FontStyle](../../aspose.gis.rendering.labelings/simplelabeling/fontstyle/) { get; set; } | Gaya yang diterapkan pada teks. |
| [GeometryExpression](../../aspose.gis.rendering.labelings/simplelabeling/geometryexpression/) { get; set; } | Menyediakan cara untuk mengganti geometri fitur dengan yang dimodifikasi untuk pelabelan. Callback ini dipanggil pertama kali setelah [`FeatureBasedConfiguration`](./featurebasedconfiguration/). Defaultnya adalah `null` (gunakan geometri fitur apa adanya). |
| [HaloColor](../../aspose.gis.rendering.labelings/simplelabeling/halocolor/) { get; set; } | Warna halo (stroke) di sekitar teks. |
| [HaloSize](../../aspose.gis.rendering.labelings/simplelabeling/halosize/) { get; set; } | Ukuran halo (stroke) di sekitar teks. |
| [LabelAttribute](../../aspose.gis.rendering.labelings/simplelabeling/labelattribute/) { get; set; } | Nama atribut yang digunakan sebagai sumber label. Diabaikan jika [`LabelExpression`](./labelexpression/) sudah diatur. Baik [`LabelAttribute`](./labelattribute/) maupun [`LabelExpression`](./labelexpression/) harus diatur sebelum rendering; InvalidOperationException akan dilempar jika tidak. |
| [LabelExpression](../../aspose.gis.rendering.labelings/simplelabeling/labelexpression/) { get; set; } | Menyediakan cara untuk menyesuaikan dan memformat teks label. Jika diatur, akan menggantikan [`LabelAttribute`](./labelattribute/). Baik [`LabelAttribute`](./labelattribute/) maupun [`LabelExpression`](./labelexpression/) harus diatur sebelum rendering; InvalidOperationException akan dilempar jika tidak. |
| [MultipartMode](../../aspose.gis.rendering.labelings/simplelabeling/multipartmode/) { get; set; } | Menentukan perilaku rendering untuk geometri multipart. Defaultnya adalah All. |
| [Placement](../../aspose.gis.rendering.labelings/simplelabeling/placement/) { get; set; } | Penempatan label menentukan bagaimana label ditempatkan relatif terhadap geometri fitur. |
| [Priority](../../aspose.gis.rendering.labelings/simplelabeling/priority/) { get; set; } | Menunjukkan prioritas label ini jika tumpang tindih dengan label lain. Label dengan prioritas lebih rendah tidak akan dirender. Defaultnya adalah 1000. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [Clone](../../aspose.gis.rendering.labelings/simplelabeling/clone/)() | Mengkloning instance ini. |

### Lihat Juga

* class [Labeling](../labeling/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


