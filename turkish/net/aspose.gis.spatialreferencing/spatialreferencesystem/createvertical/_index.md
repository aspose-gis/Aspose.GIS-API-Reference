---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "Aspose.GIS for .NET API Referansı"
description: "SpatialReferenceSystem yöntemi. Dikey SRS oluştur"
type: docs
weight: 390
url: /tr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

Dikey SRS oluştur.

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | String | SRS'nin adı. `null` ise. |
| verticalDatum | VerticalDatum | SRS'de kullanılacak datum. |
| verticalUnit | Unit | SRS'de kullanılacak birim. `null` ise, [`Meter`](../../unit/meter/) kullanılacaktır. |
| verticalAxis | Eksen | SRS'de kullanılacak, \"up\" (yukarı) veya \"down\" (aşağı) yönlü eksen. `null` ise, yukarı yönlü eksen kullanılacaktır. |
| tanımlayıcı | Tanımlayıcı | SRS'ye eklenecek tanımlayıcı. Bir tanımlayıcı eklemek diğer SRS parametrelerini değiştirmez. Tanımlayıcı ve SRS parametrelerinin tutarlılığını sağlamak size kalmıştır. |

### Dönüş Değeri

Yeni Dikey SRS.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | *verticalAxis* yönü yukarı ya da aşağı değil. |
| ArgumentNullException | Gerekli parametrelerden bazıları null. |

### Ayrıca Bakınız

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


