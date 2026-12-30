---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "Aspose.GIS for .NET API Referansı"
description: "SpatialReferenceSystem yöntemi. Özel parametrelerden projeksiyonlu SRS oluştur"
type: docs
weight: 380
url: /tr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

Özel parametrelerden projeksiyonlu SRS oluştur.

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| parametreler | ProjectedSpatialReferenceSystemParameters | Oluşturulacak parametreler. |
| tanımlayıcı | Tanımlayıcı | SRS'ye eklenecek tanımlayıcı. Bir tanımlayıcı eklemek diğer SRS parametrelerini değiştirmez. Tanımlayıcı ve SRS parametrelerinin tutarlılığını sağlamak size kalmıştır. |

### Dönüş Değeri

Yeni projeksiyonlu SRS.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Parametrelerdeki temel SRS `null` değerindedir. Parametrelerdeki projeksiyon yöntemi `null` değerindedir. |

### Ayrıca Bakınız

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


