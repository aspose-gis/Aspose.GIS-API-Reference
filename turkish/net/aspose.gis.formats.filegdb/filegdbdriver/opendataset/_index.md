---
title: "FileGdbDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FileGdbDriver yöntemi. Veri kümesini açar"
type: docs
weight: 80
url: /tr/net/aspose.gis.formats.filegdb/filegdbdriver/opendataset/
---
## OpenDataset(string, FileGdbOptions) {#opendataset_5}

Veri kümesini açar.

```csharp
public Dataset OpenDataset(string path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Veri kümesinden katman okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../canopendatasets/)). |

### Ayrıca Bakınız

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Veri kümesini açar.

```csharp
public override Dataset OpenDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Veri kümesinden katman okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../canopendatasets/)). |

### Ayrıca Bakınız

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, FileGdbOptions) {#opendataset_2}

Veri kümesini açar.

```csharp
public Dataset OpenDataset(AbstractPath path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Veri kümesinden katman okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../canopendatasets/)). |

### Ayrıca Bakınız

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


