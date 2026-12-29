---
title: "Kelas EsriJsonDriver"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Aspose.Gis.Formats.EsriJson.EsriJsonDriver kelas. Sebuah driver untuk format EsriJson"
type: docs
weight: 1820
url: /id/net/aspose.gis.formats.esrijson/esrijsondriver/
---
## EsriJsonDriver class

Driver untuk format EsriJson.

```csharp
public sealed class EsriJsonDriver : FileDriver
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| override [CanCreateDatasets](../../aspose.gis.formats.esrijson/esrijsondriver/cancreatedatasets/) { get; } | Mendapatkan nilai yang menunjukkan apakah driver ini dapat membuat dataset. |
| override [CanCreateLayers](../../aspose.gis.formats.esrijson/esrijsondriver/cancreatelayers/) { get; } | Mendapatkan nilai yang menunjukkan apakah driver ini dapat membuat lapisan vektor. |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | Mendapatkan nilai yang menunjukkan apakah driver ini dapat membuka dataset. |
| override [CanOpenLayers](../../aspose.gis.formats.esrijson/esrijsondriver/canopenlayers/) { get; } | Mendapatkan nilai yang menunjukkan apakah driver ini dapat membuka lapisan vektor. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath) | Membuat dataset. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string) | Membuat dataset. |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath, DriverOptions) | Membuat dataset. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string, DriverOptions) | Membuat dataset. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath) | Membuat lapisan dan membukanya untuk menambahkan. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string) | Membuat lapisan dan membukanya untuk menambahkan. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, DriverOptions) | Membuat lapisan dan membukanya untuk menambahkan. |
| [CreateLayer](../../aspose.gis.formats.esrijson/esrijsondriver/createlayer/#createlayer_3)(AbstractPath, EsriJsonOptions) | Membuat lapisan dan membukanya untuk menambahkan fitur baru. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, SpatialReferenceSystem) | Membuat lapisan dan membukanya untuk menambahkan. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions) | Membuat lapisan dan membukanya untuk menambahkan. |
| [CreateLayer](../../aspose.gis.formats.esrijson/esrijsondriver/createlayer/#createlayer_9)(string, EsriJsonOptions) | Membuat lapisan dan membukanya untuk menambahkan fitur baru. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, SpatialReferenceSystem) | Membuat lapisan dan membukanya untuk menambahkan. |
| override [CreateLayer](../../aspose.gis.formats.esrijson/esrijsondriver/createlayer/#createlayer_2)(AbstractPath, DriverOptions, SpatialReferenceSystem) | Membuat lapisan dan membukanya untuk menambahkan fitur baru. |
| [CreateLayer](../../aspose.gis.formats.esrijson/esrijsondriver/createlayer/#createlayer_4)(AbstractPath, EsriJsonOptions, SpatialReferenceSystem) | Membuat lapisan dan membukanya untuk menambahkan fitur baru. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions, SpatialReferenceSystem) | Membuat lapisan dan membukanya untuk menambahkan. |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/)(AbstractPath, DriverOptions) | Membuka lapisan untuk penyuntingan. |
| [EditLayer](../../aspose.gis/filedriver/editlayer/)(string, DriverOptions) | Membuka lapisan untuk penyuntingan. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath) | Membuka dataset. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string) | Membuka dataset. |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath, DriverOptions) | Membuka dataset. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string, DriverOptions) | Membuka dataset. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(AbstractPath) | Membuka lapisan untuk dibaca. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string) | Membuka lapisan untuk dibaca. |
| override [OpenLayer](../../aspose.gis.formats.esrijson/esrijsondriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | Membuka lapisan untuk membaca. |
| [OpenLayer](../../aspose.gis.formats.esrijson/esrijsondriver/openlayer/#openlayer_2)(AbstractPath, EsriJsonOptions) | Membuka lapisan untuk membaca. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string, DriverOptions) | Membuka lapisan untuk dibaca. |
| [OpenLayer](../../aspose.gis.formats.esrijson/esrijsondriver/openlayer/#openlayer_5)(string, EsriJsonOptions) | Membuka lapisan untuk membaca. |
| override [SupportsSpatialReferenceSystem](../../aspose.gis.formats.esrijson/esrijsondriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | Menentukan apakah sistem referensi spasial yang ditentukan didukung oleh driver. |

### Lihat Juga

* class [FileDriver](../../aspose.gis/filedriver/)
* namespace [Aspose.Gis.Formats.EsriJson](../../aspose.gis.formats.esrijson/)
* assembly [Aspose.GIS](../../)


