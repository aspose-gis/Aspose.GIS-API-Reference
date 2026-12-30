---
title: "VectorLayer.NearestTo"
second_title: "Aspose.GIS for .NET API Referansı"
description: "VectorLayer yöntemi. Sağlanan koordinata en yakın feature'ı alır"
type: docs
weight: 170
url: /tr/net/aspose.gis/vectorlayer/nearestto/
---
## NearestTo(double, double) {#nearestto_1}

Sağlanan koordinata en yakın özelliği alır.

```csharp
public Feature NearestTo(double x, double y)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| x | Double | Koordinatın X'i. |
| y | Double | Koordinatın Y'si. |

### Dönüş Değeri

Sağlanan koordinata en yakın feature.

### Ayrıca Bakınız

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## NearestTo(IPoint) {#nearestto}

Sağlanan noktaya en yakın özelliği alır.

```csharp
public Feature NearestTo(IPoint point)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nokta | IPoint | Nokta. |

### Dönüş Değeri

Sağlanan noktaya en yakın feature.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Nokta `null`. |
| ArgumentException | Nokta boş veya geçerli değil. |

### Ayrıca Bakınız

* class [Feature](../../feature/)
* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


