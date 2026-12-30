---
title: "Dataset.CreateLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Dataset yöntemi. Yeni bir vektör katmanı oluşturur ve ekleme için açar"
type: docs
weight: 70
url: /tr/net/aspose.gis/dataset/createlayer/
---
## CreateLayer() {#createlayer}

Yeni bir vektör katmanı oluşturur ve ekleme için açar.

```csharp
public virtual VectorLayer CreateLayer()
```

### Dönüş Değeri

Yazma için açılmış bir [`VectorLayer`](../../vectorlayer/).

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_2}

Yeni bir vektör katmanı oluşturur ve ekleme için açar.

```csharp
public virtual VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Yeni katmanın uzamsal referans sistemi. |

### Dönüş Değeri

Yazma için açılmış bir [`VectorLayer`](../../vectorlayer/).

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(DriverOptions, SpatialReferenceSystem) {#createlayer_1}

Yeni bir vektör katmanı oluşturur ve ekleme için açar.

```csharp
public virtual VectorLayer CreateLayer(DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| seçenekler | DriverOptions | Açma seçenekleri. |
| spatialReferenceSystem | SpatialReferenceSystem | Yeni katmanın uzamsal referans sistemi. |

### Dönüş Değeri

Yazma için açılmış bir [`VectorLayer`](../../vectorlayer/).

### İstisnalar

| istisna | koşul |
| --- | --- |
| NotSupportedException | Bu veri kümesi için katman oluşturma desteklenmiyor. |
| IOException | Bir G/Ç hatası oluştu. |
| [GisException](../../gisexception/) | Katman oluşturulurken hata oluştu. |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_4}

Belirtilen adla yeni bir vektör katmanı oluşturur ve ekleme için açar.

```csharp
public virtual VectorLayer CreateLayer(string name, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | String | Katmanın adı. |
| spatialReferenceSystem | SpatialReferenceSystem | Yeni katmanın uzamsal referans sistemi. |

### Dönüş Değeri

Yazma için açılmış bir [`VectorLayer`](../../vectorlayer/).

### İstisnalar

| istisna | koşul |
| --- | --- |
| NotSupportedException | Bu veri kümesi için katman oluşturma desteklenmiyor. |
| IOException | Bir G/Ç hatası oluştu. |
| [GisException](../../gisexception/) | Katman oluşturulurken hata oluştu. |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

Belirtilen adla yeni bir vektör katmanı oluşturur ve ekleme için açar.

```csharp
public virtual VectorLayer CreateLayer(string name, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | String | Katmanın adı. |
| seçenekler | DriverOptions | Açma seçenekleri. |
| spatialReferenceSystem | SpatialReferenceSystem | Yeni katmanın uzamsal referans sistemi. |

### Dönüş Değeri

Yazma için açılmış bir [`VectorLayer`](../../vectorlayer/).

### İstisnalar

| istisna | koşul |
| --- | --- |
| NotSupportedException | Bu veri kümesi için katman oluşturma desteklenmiyor. |
| IOException | Bir G/Ç hatası oluştu. |
| [GisException](../../gisexception/) | Katman oluşturulurken hata oluştu. |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


