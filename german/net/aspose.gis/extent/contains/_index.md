---
title: "Extent.Contains"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Extent-Methode. Bestimmt, ob dieses Extent eine durch die Argumente definierte Koordinate enthält"
type: docs
weight: 120
url: /de/net/aspose.gis/extent/contains/
---
## Contains(double, double) {#contains_2}

Bestimmt, ob dieser Ausdehnungsbereich eine durch die Argumente definierte Koordinate enthält.

```csharp
public bool Contains(double x, double y)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| x | Double | X der Koordinate. |
| y | Double | Y der Koordinate. |

### Rückgabewert

Wert, der angibt, ob die Koordinate innerhalb der Begrenzungsbox liegt.

## Bemerkungen

Koordinaten, die sich auf den Grenzen dieses [`Extent`](../) befinden, gelten als von diesem [`Extent`](../) enthalten.

### Siehe auch

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(Extent) {#contains}

Bestimmt, ob dieser Ausdehnungsbereich das Argument enthält.

```csharp
public bool Contains(Extent extent)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ausdehnung | Ausdehnung | Ein anderer Extent. |

### Rückgabewert

Wert, der angibt, ob dieses Extent das Argument enthält.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dieses Extents und des Arguments sind beide nicht `null` und nicht gleich. |

## Bemerkungen

Koordinaten, die sich auf den Grenzen dieses [`Extent`](../) befinden, gelten als von diesem [`Extent`](../) enthalten. Aus diesem Grund werden gleiche Extents als gegenseitig enthaltend betrachtet.

### Siehe auch

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(IGeometry) {#contains_1}

Bestimmt, ob dieser Ausdehnungsbereich das Argument enthält.

```csharp
public bool Contains(IGeometry geometry)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Geometrie | IGeometry | Eine Geometrie zum Testen der Einschließung. |

### Rückgabewert

Wert, der angibt, ob dieses Extent das Argument enthält.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dieses Extents und des Arguments sind beide nicht `null` und nicht gleich. |

## Bemerkungen

Koordinaten, die sich auf den Grenzen dieses [`Extent`](../) befinden, gelten als von diesem [`Extent`](../) enthalten.

### Siehe auch

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


