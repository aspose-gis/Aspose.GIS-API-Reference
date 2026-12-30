---
title: "IGeometry.AsBinary"
second_title: "Aspose.GIS för .NET API-referens"
description: "IGeometry-metod. Översätter denna geometri till dess WellKnown Binary-representation"
type: docs
weight: 100
url: /sv/net/aspose.gis.geometries/igeometry/asbinary/
---
## AsBinary() {#asbinary}

Översätter denna geometri till dess Well-Known Binary-representation.

```csharp
public byte[] AsBinary()
```

### Returvärde

Well-Known Binary-representation av denna geometri.

## Anmärkningar

Utdata från denna metod är i Iso WKB-variant.

### Se även

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

Översätter denna geometri till dess Well-Known Binary-representation.

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| variant | WkbVariant | Well-Known Binary-variant att använda. |

### Returvärde

Well-Known Binary-representation av denna geometri.

### Undantag

| undantag | villkor |
| --- | --- |
| NotSupportedException | Geometry kan inte representeras i den begärda WKB-varianten. För närvarande sker detta när [`HasCurveGeometry`](../hascurvegeometry/) för geometrin är `true` och WKB-varianten är SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* är inte en giltig [`WkbVariant`](../../wkbvariant/). |

### Se även

* enum [WkbVariant](../../wkbvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


