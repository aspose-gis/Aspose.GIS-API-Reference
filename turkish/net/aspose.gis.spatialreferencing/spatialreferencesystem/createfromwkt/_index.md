---
title: "SpatialReferenceSystem.CreateFromWkt"
second_title: "Aspose.GIS for .NET API Referansı"
description: "SpatialReferenceSystem yöntemi. WKT WellKnown Text dizesine dayalı yeni bir SpatialReferenceSystem oluşturur"
type: docs
weight: 20
url: /tr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/
---
## SpatialReferenceSystem.CreateFromWkt method

Yeni bir `SpatialReferenceSystem` oluşturur, WKT (Well-Known Text) dizesine dayanarak.

```csharp
public static SpatialReferenceSystem CreateFromWkt(string wkt)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| wkt | String | WKT dizesi. |

### Dönüş Değeri

Yeni `SpatialReferenceSystem`.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| FormatException | wkt değerlerinin hiyerarşisi, sırası veya türleri yanlış. |
| NotSupportedException | WKT kök öğesi desteklenmiyor (örnek olarak FITTED_CS'dir). |

### Ayrıca Bakınız

* method [TryCreateFromWkt](../trycreatefromwkt/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


