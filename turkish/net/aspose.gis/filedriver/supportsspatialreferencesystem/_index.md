---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FileDriver yöntemi. Belirtilen uzamsal referans sisteminin sürücü tarafından desteklenip desteklenmediğini belirler"
type: docs
weight: 100
url: /tr/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

Belirtilen uzamsal referans sisteminin sürücü tarafından desteklenip desteklenmediğini belirler.

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Boolean değer, belirtilen uzamsal referans sisteminin sürücü tarafından desteklenip desteklenmediğini gösterir. `null` herhangi bir sürücü tarafından desteklenmiş kabul edilir.

## Açıklamalar

Uzamsal referans sistemi desteklenmiyorsa ve bunu [`CreateLayer`](../createlayer/) yöntemine geçirirseniz, bir NotSupportedException fırlatılacaktır.

### Ayrıca Bakınız

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


