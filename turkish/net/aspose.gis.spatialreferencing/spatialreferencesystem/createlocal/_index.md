---
title: "SpatialReferenceSystem.CreateLocal"
second_title: "Aspose.GIS for .NET API Referansı"
description: "SpatialReferenceSystem yöntemi. Yerel Spatial Reference System oluştur"
type: docs
weight: 370
url: /tr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/
---
## SpatialReferenceSystem.CreateLocal method

Yerel Uzamsal Referans Sistemi oluştur.

```csharp
public static LocalSpatialReferenceSystem CreateLocal(string name, LocalDatum datum, Unit unit, 
    ICollection<Axis> axises, Identifier identifier = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | String | Spatial Reference System adı. |
| datum | LocalDatum | SRS'de kullanılacak datum. |
| birim | Birim | SRS içinde kullanılacak birim. |
| eksenler | ICollection`1 | SRS içinde kullanılacak eksenler. Boş olmamalıdır. |
| tanımlayıcı | Tanımlayıcı | SRS'ye eklenecek tanımlayıcı. Bir tanımlayıcı eklemek diğer SRS parametrelerini değiştirmez. Tanımlayıcı ve SRS parametrelerinin tutarlılığını sağlamak size kalmıştır. |

### Dönüş Değeri

Yeni Yerel Spatial Reference System.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | En az bir eksen olmalıdır. |
| InvalidOperationException | *axises* boş. |
| ArgumentNullException | Herhangi bir argüman, *identifier* hariç, null. |

### Ayrıca Bakınız

* class [LocalSpatialReferenceSystem](../../localspatialreferencesystem/)
* class [LocalDatum](../../localdatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


