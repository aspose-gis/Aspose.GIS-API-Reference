---
title: "Kelas FileDriver"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.FileDriver. Driver untuk format berbasis file tertentu"
type: docs
weight: 1670
url: /id/net/aspose.gis/filedriver/
---
## FileDriver class

Driver untuk format berbasis file tertentu.

```csharp
public abstract class FileDriver : Driver
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| abstract [CanCreateDatasets](../../aspose.gis/filedriver/cancreatedatasets/) { get; } | Mendapatkan nilai yang menunjukkan apakah driver ini dapat membuat dataset. |
| abstract [CanCreateLayers](../../aspose.gis/filedriver/cancreatelayers/) { get; } | Mendapatkan nilai yang menunjukkan apakah driver ini dapat membuat lapisan vektor. |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | Mendapatkan nilai yang menunjukkan apakah driver ini dapat membuka dataset. |
| abstract [CanOpenLayers](../../aspose.gis/filedriver/canopenlayers/) { get; } | Mendapatkan nilai yang menunjukkan apakah driver ini dapat membuka lapisan vektor. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset)(AbstractPath) | Membuat dataset. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_2)(string) | Membuat dataset. |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_1)(AbstractPath, DriverOptions) | Membuat dataset. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_3)(string, DriverOptions) | Membuat dataset. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer)(AbstractPath) | Membuat lapisan dan membukanya untuk menambahkan. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_4)(string) | Membuat lapisan dan membukanya untuk menambahkan. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_1)(AbstractPath, DriverOptions) | Membuat lapisan dan membukanya untuk menambahkan. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_3)(AbstractPath, SpatialReferenceSystem) | Membuat lapisan dan membukanya untuk menambahkan. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_5)(string, DriverOptions) | Membuat lapisan dan membukanya untuk menambahkan. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_7)(string, SpatialReferenceSystem) | Membuat lapisan dan membukanya untuk menambahkan. |
| abstract [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_2)(AbstractPath, DriverOptions, SpatialReferenceSystem) | Membuat lapisan dan membukanya untuk menambahkan. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_6)(string, DriverOptions, SpatialReferenceSystem) | Membuat lapisan dan membukanya untuk menambahkan. |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/#editlayer)(AbstractPath, DriverOptions) | Membuka lapisan untuk penyuntingan. |
| [EditLayer](../../aspose.gis/filedriver/editlayer/#editlayer_1)(string, DriverOptions) | Membuka lapisan untuk penyuntingan. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset)(AbstractPath) | Membuka dataset. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_2)(string) | Membuka dataset. |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_1)(AbstractPath, DriverOptions) | Membuka dataset. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_3)(string, DriverOptions) | Membuka dataset. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer)(AbstractPath) | Membuka lapisan untuk dibaca. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_2)(string) | Membuka lapisan untuk dibaca. |
| abstract [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | Membuka lapisan untuk dibaca. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_3)(string, DriverOptions) | Membuka lapisan untuk dibaca. |
| abstract [SupportsSpatialReferenceSystem](../../aspose.gis/filedriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | Menentukan apakah sistem referensi spasial yang ditentukan didukung oleh driver. |

### Lihat Juga

* class [Driver](../driver/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


