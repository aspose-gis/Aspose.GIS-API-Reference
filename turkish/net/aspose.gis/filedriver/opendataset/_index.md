---
title: "FileDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FileDriver yöntemi. Veri setini açar"
type: docs
weight: 80
url: /tr/net/aspose.gis/filedriver/opendataset/
---
## OpenDataset(string) {#opendataset_2}

Veri kümesini açar.

```csharp
public Dataset OpenDataset(string path)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Veri kümesinin yolu. |

### Dönüş Değeri

Bir [`Dataset`](../../dataset/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../canopendatasets/)). |

### Ayrıca Bakınız

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath) {#opendataset}

Veri kümesini açar.

```csharp
public Dataset OpenDataset(AbstractPath path)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Veri kümesinin yolu. |

### Dönüş Değeri

Bir [`Dataset`](../../dataset/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../canopendatasets/)). |

### Ayrıca Bakınız

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(string, DriverOptions) {#opendataset_3}

Veri kümesini açar.

```csharp
public Dataset OpenDataset(string path, DriverOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Veri kümesinin yolu. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`Dataset`](../../dataset/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../canopendatasets/)). |

### Ayrıca Bakınız

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Veri kümesini açar.

```csharp
public virtual Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Veri kümesinin yolu. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`Dataset`](../../dataset/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../canopendatasets/)). |

### Ayrıca Bakınız

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


