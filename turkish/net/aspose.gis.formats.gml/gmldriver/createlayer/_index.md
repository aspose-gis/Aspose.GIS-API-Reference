---
title: "GmlDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "GmlDriver yöntemi. Bir katman oluşturur ve yeni özellikler eklemek için açar"
type: docs
weight: 40
url: /tr/net/aspose.gis.formats.gml/gmldriver/createlayer/
---
## CreateLayer(string, GmlOptions) {#createlayer_7}

Bir katman oluşturur ve yeni öznitelikler eklemek için açar.

```csharp
public VectorLayer CreateLayer(string path, GmlOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| seçenekler | GmlOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`VectorLayer`](../../../aspose.gis/vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Katman zaten mevcut. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [GmlOptions](../../gmloptions/)
* class [GmlDriver](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmldriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Bir katman oluşturur ve yeni öznitelikler eklemek için açar.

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

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GmlDriver](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmldriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, GmlOptions, SpatialReferenceSystem) {#createlayer_8}

Bir katman oluşturur ve yeni öznitelikler eklemek için açar.

```csharp
public VectorLayer CreateLayer(string path, GmlOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| seçenekler | GmlOptions | Sürücüye özgü seçenekler. |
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
* class [GmlOptions](../../gmloptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GmlDriver](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmldriver/)
* assembly [Aspose.GIS](../../../)


