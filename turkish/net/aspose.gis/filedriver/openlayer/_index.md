---
title: "FileDriver.OpenLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FileDriver yöntemi. Katmanı okuma için açar"
type: docs
weight: 90
url: /tr/net/aspose.gis/filedriver/openlayer/
---
## OpenLayer(string) {#openlayer_2}

Katmanı okumak için açar.

```csharp
public VectorLayer OpenLayer(string path)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |

### Dönüş Değeri

Bir [`VectorLayer`](../../vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Dosyadan özelliği okurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü vektör katmanlarını açamıyor (bkz. [`CanOpenLayers`](../canopenlayers/)). |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Katmanı okumak için açar.

```csharp
public VectorLayer OpenLayer(AbstractPath path)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |

### Dönüş Değeri

Bir [`VectorLayer`](../../vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Dosyadan özelliği okurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü vektör katmanlarını açamıyor (bkz. [`CanOpenLayers`](../canopenlayers/)). |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, DriverOptions) {#openlayer_3}

Katmanı okumak için açar.

```csharp
public VectorLayer OpenLayer(string path, DriverOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`VectorLayer`](../../vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Dosyadan özelliği okurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü vektör katmanlarını açamıyor (bkz. [`CanOpenLayers`](../canopenlayers/)). |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, DriverOptions) {#openlayer_1}

Katmanı okumak için açar.

```csharp
public abstract VectorLayer OpenLayer(AbstractPath path, DriverOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`VectorLayer`](../../vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Dosyadan özelliği okurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü vektör katmanlarını açamıyor (bkz. [`CanOpenLayers`](../canopenlayers/)). |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


