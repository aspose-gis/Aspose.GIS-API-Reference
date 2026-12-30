---
title: "CircularString.AddPoint"
second_title: "Aspose.GIS för .NET API-referens"
description: "CircularString metod. Lägger till en punkt i slutet av den cirkulära strängen"
type: docs
weight: 120
url: /sv/net/aspose.gis.geometries/circularstring/addpoint/
---
## AddPoint(IPoint) {#addpoint}

Lägger till en punkt i slutet av den cirkulära strängen.

```csharp
public void AddPoint(IPoint point)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| punkt | IPoint | Punkten att lägga till. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | Argumentet är tomt (dess [`IsEmpty`](../../igeometry/isempty/) är `true`). |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för denna geometri och [`SpatialReferenceSystem`](../spatialreferencesystem/) för argumentet är båda inte `null` och är inte lika varandra. |

### Se även

* interface [IPoint](../../ipoint/)
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double) {#addpoint_1}

Lägger till en punkt i slutet av den cirkulära strängen.

```csharp
public void AddPoint(double x, double y)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| x | Double | Värdet för X-koordinaten. |
| y | Double | Värdet för Y-koordinaten. |

### Se även

* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double) {#addpoint_2}

Lägger till en punkt i slutet av den cirkulära strängen.

```csharp
public void AddPoint(double x, double y, double z)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| x | Double | Värdet för X-koordinaten. |
| y | Double | Värdet för Y-koordinaten. |
| z | Double | Värdet för Z-koordinaten. |

### Se även

* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double, double) {#addpoint_3}

Lägger till en punkt i slutet av den cirkulära strängen.

```csharp
public void AddPoint(double x, double y, double z, double m)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| x | Double | Värdet för X-koordinaten. |
| y | Double | Värdet för Y-koordinaten. |
| z | Double | Värdet för Z-koordinaten. |
| m | Double | Värdet för M-koordinaten. |

### Se även

* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)


