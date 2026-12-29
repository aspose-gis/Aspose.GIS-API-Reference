---
title: "Kelas Dataset"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Dataset. Dataset adalah kumpulan instance VectorLayer."
type: docs
weight: 1430
url: /id/net/aspose.gis/dataset/
---
## Dataset class

Dataset adalah kumpulan instance [`VectorLayer`](../vectorlayer/).

```csharp
public abstract class Dataset : IDisposable
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| virtual [CanCreateLayers](../../aspose.gis/dataset/cancreatelayers/) { get; } | Mendapatkan nilai yang menunjukkan apakah dataset ini dapat membuat lapisan vektor. |
| virtual [CanRemoveLayers](../../aspose.gis/dataset/canremovelayers/) { get; } | Mendapatkan nilai yang menunjukkan apakah dataset ini dapat menghapus lapisan vektor. |
| abstract [Driver](../../aspose.gis/dataset/driver/) { get; } | Mendapatkan [`Driver`](./driver/) yang menginstansiasi dataset ini. |
| abstract [LayersCount](../../aspose.gis/dataset/layerscount/) { get; } | Mendapatkan jumlah lapisan dalam dataset ini. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| static [Create](../../aspose.gis/dataset/create/#create)(AbstractPath, FileDriver) | Membuat dataset. |
| static [Create](../../aspose.gis/dataset/create/#create_2)(string, FileDriver) | Membuat dataset. |
| static [Create](../../aspose.gis/dataset/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Membuat dataset. |
| static [Create](../../aspose.gis/dataset/create/#create_3)(string, FileDriver, DriverOptions) | Membuat dataset. |
| static [Open](../../aspose.gis/dataset/open/#open)(AbstractPath, FileDriver) | Membuka dataset. |
| static [Open](../../aspose.gis/dataset/open/#open_2)(IDbConnection, DatabaseDriver) | Membuka dataset. |
| static [Open](../../aspose.gis/dataset/open/#open_3)(string, FileDriver) | Membuka dataset. |
| static [Open](../../aspose.gis/dataset/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Membuka dataset. |
| static [Open](../../aspose.gis/dataset/open/#open_4)(string, FileDriver, DriverOptions) | Membuka dataset. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer)() | Membuat lapisan vektor baru dan membukanya untuk menambahkan. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_2)(SpatialReferenceSystem) | Membuat lapisan vektor baru dan membukanya untuk menambahkan. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_1)(DriverOptions, SpatialReferenceSystem) | Membuat lapisan vektor baru dan membukanya untuk menambahkan. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_4)(string, SpatialReferenceSystem) | Membuat lapisan vektor baru dengan nama yang ditentukan dan membukanya untuk menambahkan. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_3)(string, DriverOptions, SpatialReferenceSystem) | Membuat lapisan vektor baru dengan nama yang ditentukan dan membukanya untuk menambahkan. |
| [Dispose](../../aspose.gis/dataset/dispose/)() | Melepaskan sumber daya yang digunakan oleh `Dataset`. |
| abstract [EditLayer](../../aspose.gis/dataset/editlayer/)(string, DriverOptions, SpatialReferenceSystem) | Membuka lapisan dengan nama yang ditentukan untuk penyuntingan. |
| abstract [EditLayerAt](../../aspose.gis/dataset/editlayerat/)(int, DriverOptions, SpatialReferenceSystem) | Membuka lapisan dengan nama yang ditentukan untuk penyuntingan. |
| abstract [GetLayerName](../../aspose.gis/dataset/getlayername/)(int) | Mendapatkan nama lapisan pada indeks yang ditentukan. |
| virtual [HasLayerWithName](../../aspose.gis/dataset/haslayerwithname/)(string) | Periksa apakah dataset saat ini memiliki lapisan dengan nama tertentu |
| abstract [OpenLayer](../../aspose.gis/dataset/openlayer/)(string, DriverOptions) | Membuka lapisan dengan nama yang ditentukan untuk membaca. |
| abstract [OpenLayerAt](../../aspose.gis/dataset/openlayerat/)(int, DriverOptions) | Membuka lapisan pada indeks yang ditentukan untuk membaca. |
| virtual [RemoveLayer](../../aspose.gis/dataset/removelayer/)(string) | Menghapus lapisan vektor dengan nama yang ditentukan. |
| virtual [RemoveLayerAt](../../aspose.gis/dataset/removelayerat/)(int) | Menghapus lapisan vektor pada indeks yang ditentukan. |
| virtual [RenameLayer](../../aspose.gis/dataset/renamelayer/)(string, string) | Ganti nama lapisan dalam dataset |

### Lihat Juga

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


