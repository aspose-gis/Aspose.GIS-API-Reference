---
title: "SpatialReferenceSystem.Validate"
second_title: "Aspose.GIS for .NET API Referansı"
description: "SpatialReferenceSystem yöntemi. Bu SRS'nin geçerli olup olmadığını belirler"
type: docs
weight: 240
url: /tr/net/aspose.gis.spatialreferencing/spatialreferencesystem/validate/
---
## SpatialReferenceSystem.Validate method

Bu SRS'nin geçerli olup olmadığını belirleyin.

```csharp
public abstract bool Validate(out string errorMessage)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| errorMessage | String& | Yöntem `false` döndürürse, bu geçersizlik açıklamasıdır. |

### Dönüş Değeri

SRS geçerliyse `true`, aksi takdirde `false`.

## Açıklamalar

Geçerli SRS geçerli bir elipsoide sahip olmalıdır. - Coğrafi SRS, tam olarak bir Doğu/Batı ekseni, tam olarak bir Kuzey/Güney ekseni ve isteğe bağlı bir Yukarı/Aşağı ekseni (isteğe bağlı eksen, coğrafi SRS 2D coğrafi SRS ve dikey SRS'nin bir bileşimi olduğunda bulunur) içermelidir. - Projeksiyonlu SRS, tam olarak bir Doğu/Batı ekseni, tam olarak bir Kuzey/Güney ekseni ve isteğe bağlı bir Yukarı/Aşağı ekseni (isteğe bağlı eksen, projeksiyonlu SRS 2D coğrafi SRS ve dikey SRS'nin bir bileşimi olduğunda bulunur) içermelidir. - Jeosantrik SRS, tam olarak bir Doğu/Batı ekseni, tam olarak bir Kuzey/Güney ekseni ve tam olarak bir Diğer eksen içermelidir. - Dikey SRS, tam olarak bir Yukarı/Aşağı ekseni içermelidir. - Yerel SRS en az bir eksen içermelidir. Eksen yönleri ölçülmez. - Bileşik SRS, geçerli bir Coğrafi/Projeksiyonlu ve geçerli bir Dikey SRS'nin bir kombinasyonu olmalıdır.

### Ayrıca Bakınız

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


