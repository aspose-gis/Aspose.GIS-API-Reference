---
title: "FileDriver.CreateDataset"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FileDriver yöntemi. Bir veri kümesi oluşturur"
type: docs
weight: 50
url: /tr/net/aspose.gis/filedriver/createdataset/
---
## CreateDataset(string) {#createdataset_2}

Bir veri kümesi oluşturur.

```csharp
public Dataset CreateDataset(string path)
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
| [GisException](../../gisexception/) | Veri kümesi oluşturulurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Veri kümesi zaten mevcut. |

### Ayrıca Bakınız

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath) {#createdataset}

Bir veri kümesi oluşturur.

```csharp
public Dataset CreateDataset(AbstractPath path)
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
| [GisException](../../gisexception/) | Veri kümesi oluşturulurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Veri kümesi zaten mevcut. |

### Ayrıca Bakınız

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(string, DriverOptions) {#createdataset_3}

Bir veri kümesi oluşturur.

```csharp
public Dataset CreateDataset(string path, DriverOptions options)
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
| [GisException](../../gisexception/) | Veri kümesi oluşturulurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Veri kümesi zaten mevcut. |

### Ayrıca Bakınız

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Bir veri kümesi oluşturur.

```csharp
public virtual Dataset CreateDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../gisexception/) | Veri kümesi oluşturulurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü veri kümelerini açamaz (bkz. [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Veri kümesi zaten mevcut. |

### Ayrıca Bakınız

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


