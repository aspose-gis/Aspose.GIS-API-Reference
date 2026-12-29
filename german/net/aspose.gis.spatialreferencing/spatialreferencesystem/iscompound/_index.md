---
title: "SpatialReferenceSystem.IsCompound"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SpatialReferenceSystem-Eigenschaft. Gibt zurück, ob dieses SRS zusammengesetzt ist, also eine Vereinigung von zwei SRS. Die folgenden Kombinationen von SRS in einem zusammengesetzten SRS gelten als gültig: Geographic SRS + Vertical SRS – in diesem Fall ist der Typ des zusammengesetzten SRS Geographic. Projected SRS + Vertical SRS – in diesem Fall ist der Typ des zusammengesetzten SRS Projected. Wenn die Kombination von SRS unterschiedlich ist, ist der Typ des zusammengesetzten SRS Unknown."
type: docs
weight: 130
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/
---
## SpatialReferenceSystem.IsCompound property

Gibt zurück, ob dieses SRS zusammengesetzt ist (eine Vereinigung von zwei SRS). Die folgenden Kombinationen von SRS in einem zusammengesetzten SRS gelten als gültig: Geographic SRS + Vertical SRS, in diesem Fall ist der Typ des zusammengesetzten SRS Geographic. Projected SRS + Vertical SRS, in diesem Fall ist der Typ des zusammengesetzten SRS Projected. Wenn die Kombination der SRS unterschiedlich ist, wird der Typ des zusammengesetzten SRS Unknown.

```csharp
public virtual bool IsCompound { get; }
```

## Bemerkungen

In WKT ist dies COMPD_CS.

### Siehe auch

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


