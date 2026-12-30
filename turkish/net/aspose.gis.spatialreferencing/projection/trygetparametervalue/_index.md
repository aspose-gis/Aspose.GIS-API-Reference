---
title: "Projection.TryGetParameterValue"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Projection yöntemi. Bu projeksiyonun belirtilen adındaki parametreyi alır. Böyle bir parametre yoksa null döndürür."
type: docs
weight: 60
url: /tr/net/aspose.gis.spatialreferencing/projection/trygetparametervalue/
---
## Projection.TryGetParameterValue method

Bu projeksiyonun belirtilen adındaki parametreyi alır. Böyle bir parametre yoksa - `null` döndürür.

```csharp
public double? TryGetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | String | Parametrenin adı. |
| type | ParameterType | Parametrenin türü. Uygulanacak birim çarpanını tanımlar: tip Linear ise [`LinearParametersUnit`](../linearparametersunit/) uygulanmayacak ve sonuç metre cinsinden olacaktır. tip Angular ise [`AngularParametersUnit`](../angularparametersunit/) uygulanmayacak ve sonuç radyan cinsinden olacaktır. tip Other ise parametre değeri olduğu gibi döndürülecektir. |

### Dönüş Değeri

Belirtilen ada sahip parametre. Yoksa `null`.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman null. |

### Ayrıca Bakınız

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


