---
title: "SpatialReferenceSystem.IsCompound"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "SpatialReferenceSystem property. Devuelve si este SRS es compuesto, una unión de dos SRS. Las siguientes combinaciones de SRS en un SRS compuesto se consideran válidas: Geographic SRS + Vertical SRS; en este caso el tipo de SRS compuesto será Geographic. Projected SRS + Vertical SRS; en este caso el tipo de SRS compuesto será Projected. Si la combinación de SRS difiere, el tipo de SRS compuesto será Unknown."
type: docs
weight: 130
url: /es/net/aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/
---
## SpatialReferenceSystem.IsCompound property

Devuelve si este SRS es compuesto (una unión de dos SRS). Las siguientes combinaciones de SRS en un SRS compuesto se consideran válidas: Geographic SRS + Vertical SRS, en este caso el tipo de SRS compuesto será Geographic. Projected SRS + Vertical SRS, en este caso el tipo de SRS compuesto será Projected. Si la combinación de SRS difiere, el tipo de SRS compuesto será Unknown.

```csharp
public virtual bool IsCompound { get; }
```

## Observaciones

En WKT esto es COMPD_CS.

### Ver también

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


