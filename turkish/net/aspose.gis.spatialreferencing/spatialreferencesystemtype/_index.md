---
title: "Enum SpatialReferenceSystemType"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType enum. Uzamsal referans sisteminin tipini temsil eder"
type: docs
weight: 4720
url: /tr/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

Coğrafi referans sisteminin tipini temsil eder.

```csharp
public enum SpatialReferenceSystemType
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| Unknown | `0` | Varsayılan değer. Bu, geçersiz bir alt SRS kombinasyonuna sahip bir birleşik SRS ise [`Type`](../spatialreferencesystem/type/) metodundan döndürülebilir. [`IsCompound`](../spatialreferencesystem/iscompound/) metoduna bakın. |
| Geographic | `1` | Coğrafi SRS, açısal boylam ve açısal enlem üzerine kuruludur. Coğrafi SRS, [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) sistemine [`AsGeographic`](../spatialreferencesystem/asgeographic/) yöntemiyle dönüştürülebilir. |
| Geocentric | `2` | Geosantrik SRS, Dünya merkezinde bir başlangıç noktasına sahip üç boyutlu Kartezyen SRS'dir. Geosantrik SRS, [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) sistemine [`AsGeocentric`](../spatialreferencesystem/asgeocentric/) yöntemiyle dönüştürülebilir. |
| Projected | `3` | Projeksiyonlu SRS, doğrusal X ve doğrusal Y üzerine kuruludur. Bu, bir Coğrafi SRS üzerine bir projeksiyon uygulanmasının sonucudur. Projeksiyonlu SRS, [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) sistemine [`AsProjected`](../spatialreferencesystem/asprojected/) yöntemiyle dönüştürülebilir. |
| Vertical | `4` | Dikey SRS, doğrusal yükseklik koordinatını tanımlar. Dikey SRS, [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) sistemine [`AsVertical`](../spatialreferencesystem/asvertical/) yöntemiyle dönüştürülebilir. |
| Local | `5` | Yerel SRS, koordinatları bazı nesnelere, diğerleri ise Dünya'ya bağlar. Yerel SRS, [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) sistemine [`AsLocal`](../spatialreferencesystem/aslocal/) yöntemiyle dönüştürülebilir. |

### Ayrıca Bakınız

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


