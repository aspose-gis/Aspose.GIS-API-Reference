---
title: "ShapefileDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "ShapefileDriver yöntemi. Bir katman oluşturur ve yeni özellikler eklemek için açar"
type: docs
weight: 40
url: /tr/net/aspose.gis.formats.shapefile/shapefiledriver/createlayer/
---
## CreateLayer(string, ShapefileOptions) {#createlayer_9}

Bir katman oluşturur ve yeni öznitelikler eklemek için açar.

```csharp
public VectorLayer CreateLayer(string path, ShapefileOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| seçenekler | ShapefileOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`VectorLayer`](../../../aspose.gis/vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Katman zaten mevcut. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, ShapefileOptions) {#createlayer_3}

Bir katman oluşturur ve yeni öznitelikler eklemek için açar.

```csharp
public VectorLayer CreateLayer(AbstractPath path, ShapefileOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| seçenekler | ShapefileOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`VectorLayer`](../../../aspose.gis/vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Katman zaten mevcut. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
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
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, ShapefileOptions, SpatialReferenceSystem) {#createlayer_4}

Bir katman oluşturur ve yeni öznitelikler eklemek için açar.

```csharp
public VectorLayer CreateLayer(AbstractPath path, ShapefileOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| seçenekler | ShapefileOptions | Sürücüye özgü seçenekler. |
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
* class [ShapefileOptions](../../shapefileoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)


