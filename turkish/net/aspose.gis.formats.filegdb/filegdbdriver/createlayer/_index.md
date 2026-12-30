---
title: "FileGdbDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FileGdbDriver yöntemi. Bir katman oluşturur ve yeni özellikler eklemek için açar"
type: docs
weight: 60
url: /tr/net/aspose.gis.formats.filegdb/filegdbdriver/createlayer/
---
## CreateLayer(string, FileGdbOptions) {#createlayer_8}

Bir katman oluşturur ve yeni öznitelikler eklemek için açar.

```csharp
public VectorLayer CreateLayer(string path, FileGdbOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| seçenekler | FileGdbOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`VectorLayer`](../../../aspose.gis/vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Katman zaten mevcut. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, FileGdbOptions, SpatialReferenceSystem) {#createlayer_9}

Bir katman oluşturur ve ekleme için açar.

```csharp
public VectorLayer CreateLayer(string path, FileGdbOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| seçenekler | FileGdbOptions | Sürücüye özgü seçenekler. |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Bir [`VectorLayer`](../../../aspose.gis/vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Katman zaten mevcut. |
| NotSupportedException | Uzamsal referans sistemi sürücü tarafından desteklenmiyor. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FileGdbOptions](../../filegdboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Bir katman oluşturur ve ekleme için açar.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Bir [`VectorLayer`](../../../aspose.gis/vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Katman zaten mevcut. |
| NotSupportedException | Uzamsal referans sistemi sürücü tarafından desteklenmiyor. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, FileGdbOptions, SpatialReferenceSystem) {#createlayer_3}

Bir katman oluşturur ve ekleme için açar.

```csharp
public VectorLayer CreateLayer(AbstractPath path, FileGdbOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| seçenekler | FileGdbOptions | Sürücüye özgü seçenekler. |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Bir [`VectorLayer`](../../../aspose.gis/vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Katman zaten mevcut. |
| NotSupportedException | Uzamsal referans sistemi sürücü tarafından desteklenmiyor. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


