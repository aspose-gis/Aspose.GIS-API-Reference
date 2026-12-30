---
title: "FileGdbDriver.CreateDataset"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FileGdbDriver yöntemi. Bir veri kümesi oluşturur"
type: docs
weight: 50
url: /tr/net/aspose.gis.formats.filegdb/filegdbdriver/createdataset/
---
## CreateDataset(string, FileGdbOptions) {#createdataset_5}

Bir veri kümesi oluşturur.

```csharp
public Dataset CreateDataset(string path, FileGdbOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Veri kümesinin yolu. |
| seçenekler | FileGdbOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`Dataset`](../../../aspose.gis/dataset/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| ArgumentNullException | Yol `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Veri kümesi zaten mevcut. |

### Ayrıca Bakınız

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Bir veri kümesi oluşturur.

```csharp
public override Dataset CreateDataset(AbstractPath path, DriverOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Veri kümesinin yolu. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`Dataset`](../../../aspose.gis/dataset/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| ArgumentNullException | Yol `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Veri kümesi zaten mevcut. |

### Ayrıca Bakınız

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, FileGdbOptions) {#createdataset_2}

Bir veri kümesi oluşturur.

```csharp
public Dataset CreateDataset(AbstractPath path, FileGdbOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Veri kümesinin yolu. |
| seçenekler | FileGdbOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`Dataset`](../../../aspose.gis/dataset/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| ArgumentNullException | Yol `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Veri kümesi zaten mevcut. |

### Ayrıca Bakınız

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


