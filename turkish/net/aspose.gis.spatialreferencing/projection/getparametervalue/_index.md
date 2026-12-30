---
title: "Projection.GetParameterValue"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Projection yöntemi. Bu projeksiyonun belirtilen adındaki parametreyi alır"
type: docs
weight: 40
url: /tr/net/aspose.gis.spatialreferencing/projection/getparametervalue/
---
## Projection.GetParameterValue method

Bu projeksiyonun belirtilen adındaki parametreyi alır.

```csharp
public double GetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | String | Parametrenin adı. |
| type | ParameterType | Parametrenin türü. Uygulanacak birim çarpanını tanımlar: tip Linear ise [`LinearParametersUnit`](../linearparametersunit/) uygulanmayacak ve sonuç metre cinsinden olacaktır. tip Angular ise [`AngularParametersUnit`](../angularparametersunit/) uygulanmayacak ve sonuç radyan cinsinden olacaktır. tip Other ise parametre değeri olduğu gibi döndürülecektir. |

### Dönüş Değeri

Belirtilen ada sahip parametre.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman null. |
| InvalidOperationException | Bu adla bir parametre yok. |

### Ayrıca Bakınız

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


