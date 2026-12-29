---
title: "SpatialReferenceSystem.IsCompound"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà SpatialReferenceSystem. Restituisce se questo SRS è composto, un'unione di due SRS. Le seguenti combinazioni di SRS in un SRS composto sono considerate valide: Geographic SRS + Vertical SRS; in questo caso il tipo di SRS composto sarà Geographic. Projected SRS + Vertical SRS; in questo caso il tipo di SRS composto sarà Projected. Se la combinazione di SRS differisce, il tipo di SRS composto sarà Unknown."
type: docs
weight: 130
url: /it/net/aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/
---
## SpatialReferenceSystem.IsCompound property

Restituisce se questo SRS è composto (un'unione di due SRS). Le seguenti combinazioni di SRS in un SRS composto sono considerate valide: Geographic SRS + Vertical SRS, in tal caso il tipo di SRS composto sarà Geographic. Projected SRS + Vertical SRS, in tal caso il tipo di SRS composto sarà Projected. Se la combinazione di SRS differisce, il tipo di SRS composto sarà Unknown.

```csharp
public virtual bool IsCompound { get; }
```

## Osservazioni

In WKT questo è COMPD_CS.

### Vedi anche

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


