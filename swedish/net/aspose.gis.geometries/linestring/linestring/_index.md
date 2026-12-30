---
title: "LineString.LineString"
second_title: "Aspose.GIS för .NET API-referens"
description: "LineString‑konstruktor. Initierar en ny instans av klassen LineString"
type: docs
weight: 10
url: /sv/net/aspose.gis.geometries/linestring/linestring/
---
## LineString() {#constructor}

Initierar en ny instans av klassen [`LineString`](../).

```csharp
public LineString()
```

### Se även

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## LineString(IEnumerable&lt;IPoint&gt;) {#constructor_2}

Initierar en ny instans av klassen [`LineString`](../).

```csharp
public LineString(IEnumerable<IPoint> collection)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| samling | IEnumerable`1 | Samlingen av punkter. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | Varje punkt är tom (dess [`IsEmpty`](../../igeometry/isempty/) är `true`). |

### Se även

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## LineString(ILineString) {#constructor_1}

Initierar en ny instans av klassen [`LineString`](../).

```csharp
public LineString(ILineString other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | ILineString | Den andra linjen att kopiera data från. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |

### Se även

* interface [ILineString](../../ilinestring/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


