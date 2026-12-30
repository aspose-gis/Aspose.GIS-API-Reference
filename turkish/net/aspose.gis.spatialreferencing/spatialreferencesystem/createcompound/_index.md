---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "Aspose.GIS for .NET API Referansı"
description: "SpatialReferenceSystem yöntemi. Compound SRS oluştur."
type: docs
weight: 340
url: /tr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

Bileşik SRS oluştur.

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | String | Yeni SRS adı. |
| baş | SpatialReferenceSystem | Yeni SRS'in baş SRS'i. |
| kuyruk | SpatialReferenceSystem | Yeni SRS'in kuyruk SRS'i. |
| tanımlayıcı | Tanımlayıcı | SRS'ye eklenecek tanımlayıcı. Bir tanımlayıcı eklemek diğer SRS parametrelerini değiştirmez. Tanımlayıcı ve SRS parametrelerinin tutarlılığını sağlamak size kalmıştır. |

### Dönüş Değeri

Yeni Compound SRS.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Her argüman *identifier* dışındaysa `null`'dır. |
| InvalidOperationException | *head* veya *tail* kendileri birleştirilmiş SRS'dir. |

### Ayrıca Bakınız

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


