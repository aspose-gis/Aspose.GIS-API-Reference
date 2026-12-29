---
title: "LineString.LineString"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Constructeur LineString. Initialise une nouvelle instance de la classe LineString"
type: docs
weight: 10
url: /fr/net/aspose.gis.geometries/linestring/linestring/
---
## LineString() {#constructor}

Initialise une nouvelle instance de la classe [`LineString`](../).

```csharp
public LineString()
```

### Voir aussi

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## LineString(IEnumerable&lt;IPoint&gt;) {#constructor_2}

Initialise une nouvelle instance de la classe [`LineString`](../).

```csharp
public LineString(IEnumerable<IPoint> collection)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| collection | IEnumerable`1 | La collection de points. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L’argument est `null`. |
| ArgumentException | Tout point est vide (son [`IsEmpty`](../../igeometry/isempty/) est `true`). |

### Voir aussi

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## LineString(ILineString) {#constructor_1}

Initialise une nouvelle instance de la classe [`LineString`](../).

```csharp
public LineString(ILineString other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | ILineString | L’autre ligne dont il faut copier les données. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L’argument est `null`. |

### Voir aussi

* interface [ILineString](../../ilinestring/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


