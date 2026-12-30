---
title: "Identifier.Epsg"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Identifier yöntemi. epsgCode kodlu EPSG tanımlayıcısını temsil eden yeni bir Identifier oluşturur."
type: docs
weight: 20
url: /tr/net/aspose.gis.spatialreferencing/identifier/epsg/
---
## Identifier.Epsg method

Kod *epsgCode* ile EPSG tanımlayıcısını temsil eden yeni Identifier oluşturur.

```csharp
public static Identifier Epsg(int epsgCode)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| epsgCode | Int32 | Epsg kodu. |

### Dönüş Değeri

Yeni identifier, [`AuthorityName`](../authorityname/) "EPSG" ve [`AuthorityUniqueIdentifier`](../authorityuniqueidentifier/)*epsgCode* ile. *epsgCode* 0'dan küçükse - `null` döndür;

### Ayrıca Bakınız

* class [Identifier](../)
* namespace [Aspose.Gis.SpatialReferencing](../../identifier/)
* assembly [Aspose.GIS](../../../)


