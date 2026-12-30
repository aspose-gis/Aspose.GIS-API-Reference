---
title: "FileDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FileDriver yöntemi. Katmanı oluşturur ve ekleme için açar"
type: docs
weight: 60
url: /tr/net/aspose.gis/filedriver/createlayer/
---
## CreateLayer(string) {#createlayer_4}

Katmanı oluşturur ve ekleme için açar.

```csharp
public VectorLayer CreateLayer(string path)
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
| [GisException](../../gisexception/) | Özelliği dosyaya yazarken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü vektör katmanları oluşturamaz (bkz. [`CanCreateLayers`](../cancreatelayers/)). |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath) {#createlayer}

Katmanı oluşturur ve ekleme için açar.

```csharp
public VectorLayer CreateLayer(AbstractPath path)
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
| [GisException](../../gisexception/) | Özelliği dosyaya yazarken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü vektör katmanları oluşturamaz (bkz. [`CanCreateLayers`](../cancreatelayers/)). |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions) {#createlayer_5}

Katmanı oluşturur ve ekleme için açar.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options)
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
| ArgumentNullException | Yol `null`. |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| [GisException](../../gisexception/) | Özelliği dosyaya yazarken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü vektör katmanları oluşturamaz (bkz. [`CanCreateLayers`](../cancreatelayers/)). |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions) {#createlayer_1}

Katmanı oluşturur ve ekleme için açar.

```csharp
public VectorLayer CreateLayer(AbstractPath path, DriverOptions options)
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
| ArgumentNullException | Yol `null`. |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| [GisException](../../gisexception/) | Özelliği dosyaya yazarken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü vektör katmanları oluşturamaz (bkz. [`CanCreateLayers`](../cancreatelayers/)). |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_7}

Katmanı oluşturur ve ekleme için açar.

```csharp
public VectorLayer CreateLayer(string path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Bir [`VectorLayer`](../../vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Özelliği dosyaya yazarken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Uzamsal referans sistemi sürücü tarafından desteklenmiyor. Uzamsal referans sisteminin desteklenip desteklenmediğini kontrol etmek için [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) kullanın. |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, SpatialReferenceSystem) {#createlayer_3}

Katmanı oluşturur ve ekleme için açar.

```csharp
public VectorLayer CreateLayer(AbstractPath path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Bir [`VectorLayer`](../../vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Özelliği dosyaya yazarken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Uzamsal referans sistemi sürücü tarafından desteklenmiyor. Uzamsal referans sisteminin desteklenip desteklenmediğini kontrol etmek için [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) kullanın. |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_6}

Katmanı oluşturur ve ekleme için açar.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Bir [`VectorLayer`](../../vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| [GisException](../../gisexception/) | Özelliği dosyaya yazarken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Uzamsal referans sistemi sürücü tarafından desteklenmiyor. Uzamsal referans sisteminin desteklenip desteklenmediğini kontrol etmek için [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) kullanın. |
| NotSupportedException | Sürücü vektör katmanları oluşturamaz (bkz. [`CanCreateLayers`](../cancreatelayers/)). |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Katmanı oluşturur ve ekleme için açar.

```csharp
public abstract VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Bir [`VectorLayer`](../../vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| [GisException](../../gisexception/) | Özelliği dosyaya yazarken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Uzamsal referans sistemi sürücü tarafından desteklenmiyor. Uzamsal referans sisteminin desteklenip desteklenmediğini kontrol etmek için [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) kullanın. |
| NotSupportedException | Sürücü vektör katmanları oluşturamaz (bkz. [`CanCreateLayers`](../cancreatelayers/)). |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


