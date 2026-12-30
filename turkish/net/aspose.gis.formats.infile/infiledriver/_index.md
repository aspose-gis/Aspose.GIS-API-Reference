---
title: "Sınıf InFileDriver"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Formats.InFile.InFileDriver sınıfı. Veriyle çalışmak ve dosyada geçici kaydetmek için bir sürücü"
type: docs
weight: 1990
url: /tr/net/aspose.gis.formats.infile/infiledriver/
---
## InFileDriver class

Veriyle çalışmak ve dosyada geçici kaydetmek için bir sürücü.

```csharp
public sealed class InFileDriver : FileDriver
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| override [CanCreateDatasets](../../aspose.gis.formats.infile/infiledriver/cancreatedatasets/) { get; } | Bu sürücünün veri kümeleri oluşturup oluşturamayacağını gösteren bir değer döndürür. |
| override [CanCreateLayers](../../aspose.gis.formats.infile/infiledriver/cancreatelayers/) { get; } | Bu sürücünün vektör katmanları oluşturup oluşturamayacağını gösteren bir değer döndürür. |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | Bu sürücünün veri kümelerini açıp açamayacağını gösteren bir değer döndürür. |
| override [CanOpenLayers](../../aspose.gis.formats.infile/infiledriver/canopenlayers/) { get; } | Bu sürücünün vektör katmanlarını açıp açamayacağını gösteren bir değer döndürür. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath) | Bir veri kümesi oluşturur. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string) | Bir veri kümesi oluşturur. |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath, DriverOptions) | Bir veri kümesi oluşturur. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string, DriverOptions) | Bir veri kümesi oluşturur. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath) | Katmanı oluşturur ve ekleme için açar. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string) | Katmanı oluşturur ve ekleme için açar. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, DriverOptions) | Katmanı oluşturur ve ekleme için açar. |
| [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_3)(AbstractPath, InFileOptions) | Bir katman oluşturur ve yeni öznitelikler eklemek için açar. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, SpatialReferenceSystem) | Katmanı oluşturur ve ekleme için açar. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions) | Katmanı oluşturur ve ekleme için açar. |
| [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_9)(string, InFileOptions) | Bir katman oluşturur ve yeni öznitelikler eklemek için açar. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, SpatialReferenceSystem) | Katmanı oluşturur ve ekleme için açar. |
| override [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_2)(AbstractPath, DriverOptions, SpatialReferenceSystem) | Bir katman oluşturur ve yeni öznitelikler eklemek için açar. |
| [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_4)(AbstractPath, InFileOptions, SpatialReferenceSystem) | Bir katman oluşturur ve yeni öznitelikler eklemek için açar. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions, SpatialReferenceSystem) | Katmanı oluşturur ve ekleme için açar. |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/)(AbstractPath, DriverOptions) | Bir katmanı düzenleme için açar. |
| [EditLayer](../../aspose.gis/filedriver/editlayer/)(string, DriverOptions) | Bir katmanı düzenleme için açar. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath) | Veri kümesini açar. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string) | Veri kümesini açar. |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath, DriverOptions) | Veri kümesini açar. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string, DriverOptions) | Veri kümesini açar. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(AbstractPath) | Katmanı okumak için açar. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string) | Katmanı okumak için açar. |
| override [OpenLayer](../../aspose.gis.formats.infile/infiledriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | Bir katmanı okuma için açar. |
| [OpenLayer](../../aspose.gis.formats.infile/infiledriver/openlayer/#openlayer_2)(AbstractPath, InFileOptions) | Bir katmanı okuma için açar. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string, DriverOptions) | Katmanı okumak için açar. |
| [OpenLayer](../../aspose.gis.formats.infile/infiledriver/openlayer/#openlayer_5)(string, InFileOptions) | Bir katmanı okuma için açar. |
| override [SupportsSpatialReferenceSystem](../../aspose.gis.formats.infile/infiledriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | Belirtilen uzamsal referans sisteminin sürücü tarafından desteklenip desteklenmediğini belirler. |

### Ayrıca Bakınız

* class [FileDriver](../../aspose.gis/filedriver/)
* namespace [Aspose.Gis.Formats.InFile](../../aspose.gis.formats.infile/)
* assembly [Aspose.GIS](../../)


