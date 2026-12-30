---
title: "SpatialReferenceSystem.IsCompound"
second_title: "Aspose.GIS för .NET API-referens"
description: "SpatialReferenceSystem-egenskap. Returnerar om detta SRS är sammansatt, en union av två SRS. Följande kombinationer av SRS i ett sammansatt SRS anses vara giltiga: Geographic SRS + Vertical SRS; i detta fall blir typen av sammansatt SRS Geographic. Projected SRS + Vertical SRS; i detta fall blir typen av sammansatt SRS Projected. Om kombinationen av SRS:er skiljer sig blir typen av sammansatt SRS Unknown."
type: docs
weight: 130
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/
---
## SpatialReferenceSystem.IsCompound property

Returnerar om detta SRS är sammansatt (en förening av två SRS). Följande kombinationer av SRS i ett sammansatt SRS anses vara giltiga: Geographic SRS + Vertical SRS, i så fall blir typen av det sammansatta SRS Geographic. Projected SRS + Vertical SRS, i så fall blir typen av det sammansatta SRS Projected. Om kombinationen av SRS:er skiljer sig, blir typen av det sammansatta SRS Unknown.

```csharp
public virtual bool IsCompound { get; }
```

## Anmärkningar

I WKT är detta COMPD_CS.

### Se även

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


