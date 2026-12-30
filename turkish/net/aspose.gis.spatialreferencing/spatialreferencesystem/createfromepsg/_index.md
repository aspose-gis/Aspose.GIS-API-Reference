---
title: "SpatialReferenceSystem.CreateFromEpsg"
second_title: "Aspose.GIS for .NET API Referansı"
description: "SpatialReferenceSystem yöntemi. Belirtilen EPSG koduna dayalı bir mekansal referans sistemi oluşturur"
type: docs
weight: 10
url: /tr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/
---
## SpatialReferenceSystem.CreateFromEpsg method

Belirtilen EPSG koduna dayalı bir uzamsal referans sistemi oluştur.

```csharp
public static SpatialReferenceSystem CreateFromEpsg(int epsg)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| epsg | Int32 | Mekansal referans sisteminin EPSG kodu. |

### Dönüş Değeri

Belirtilen EPSG koduyla yeni bir mekansal referans sistemi.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | Argüman pozitif değil. |
| NotSupportedException | Belirtilen EPSG kodu bilinmiyor. |

### Ayrıca Bakınız

* method [TryCreateFromEpsg](../trycreatefromepsg/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


