---
title: "SpatialReferenceSystem.IsCompound"
second_title: "Справочник API Aspose.GIS для .NET"
description: "SpatialReferenceSystem property. Возвращает, является ли этот SRS составным, объединением двух SRS. Следующие комбинации SRS в составном SRS считаются допустимыми: Географический SRS + Вертикальный SRS — в этом случае тип составного SRS будет Географическим. Проекционный SRS + Вертикальный SRS — в этом случае тип составного SRS будет Проекционным. Если комбинация SRS отличается, тип составного SRS будет Unknown."
type: docs
weight: 130
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/
---
## SpatialReferenceSystem.IsCompound property

Возвращает, является ли эта СРС составной (объединением двух СРС). Следующие комбинации СРС в составной СРС считаются допустимыми: Geographic SRS + Vertical SRS, в этом случае тип составной СРС будет Geographic. Projected SRS + Vertical SRS, в этом случае тип составной СРС будет Projected. Если комбинация СРС отличается, тип составной СРС будет Unknown.

```csharp
public virtual bool IsCompound { get; }
```

## Примечания

В WKT это COMPD_CS.

### См. также

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


