---
title: "SpatialReferenceSystem.IsCompound"
second_title: "Aspose.GIS for .NET API Referansı"
description: "SpatialReferenceSystem özelliği. Bu SRS'nin iki SRS'nin birleşiminden oluşan bir birleşik SRS olup olmadığını döndürür. Birleşik SRS'de aşağıdaki SRS kombinasyonları geçerli kabul edilir: Coğrafi SRS + Dikey SRS, bu durumda birleşik SRS türü Coğrafi olur. Projeksiyonlu SRS + Dikey SRS, bu durumda birleşik SRS türü Projeksiyonlu olur. Eğer SRS kombinasyonu farklıysa birleşik SRS türü Bilinmiyor olur."
type: docs
weight: 130
url: /tr/net/aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/
---
## SpatialReferenceSystem.IsCompound property

Bu SRS'nin birleşik (iki SRS'nin birleşimi) olup olmadığını döndürür. Birleşik SRS'de geçerli kabul edilen SRS kombinasyonları şunlardır: Geographic SRS + Vertical SRS, bu durumda birleşik SRS'nin türü Geographic olur. Projected SRS + Vertical SRS, bu durumda birleşik SRS'nin türü Projected olur. Eğer SRS kombinasyonu farklıysa, birleşik SRS'nin türü Unknown olur.

```csharp
public virtual bool IsCompound { get; }
```

## Açıklamalar

WKT'de bu COMPD_CS'dir.

### Ayrıca Bakınız

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


