---
title: "Feature.CopyValues"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Feature yöntemi. Başka bir özelliğin öznitelik değerlerini kopyalar."
type: docs
weight: 20
url: /tr/net/aspose.gis/feature/copyvalues/
---
## Feature.CopyValues method

Özelliklerden bir başkasının öznitelik değerlerini kopyalar.

```csharp
public void CopyValues(Feature inputFeature)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| inputFeature | Feature | Değerlerin kopyalanacağı özellik. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Bu isimdeki öznitelik bu katmanda mevcut değil. |
| InvalidOperationException | Öznitelik kilitli değil. |
| InvalidOperationException | Giriş değeri null ve bu özellikteki öznitelik null olamaz. |
| [GisException](../../gisexception/) | Bir öznitelik aynı ada sahip ancak özelliklerde farklı veri tiplerine sahiptir. |

## Açıklamalar

Bu yöntem yalnızca eşleşen adlara sahip öznitelikleri kopyalar.

### Ayrıca Bakınız

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


