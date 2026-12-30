---
title: "LineString.AddPoint"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método LineString. Añade un punto al final de la línea."
type: docs
weight: 110
url: /es/net/aspose.gis.geometries/linestring/addpoint/
---
## AddPoint(IPoint) {#addpoint}

Agrega un punto al final de la línea.

```csharp
public void AddPoint(IPoint point)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| punto | IPoint | El punto a añadir. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | El argumento está vacío (su [`IsEmpty`](../../igeometry/isempty/) es `true`). |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de esta geometría y [`SpatialReferenceSystem`](../spatialreferencesystem/) del argumento no son `null` y no son iguales entre sí.` |

### Ver también

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double) {#addpoint_1}

Agrega un punto al final de la línea.

```csharp
public void AddPoint(double x, double y)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| x | Double | El valor para la coordenada X. |
| y | Double | El valor para la coordenada Y. |

### Ver también

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double) {#addpoint_2}

Agrega un punto al final de la línea.

```csharp
public void AddPoint(double x, double y, double z)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| x | Double | El valor para la coordenada X. |
| y | Double | El valor para la coordenada Y. |
| z | Double | El valor para la coordenada Z. |

### Ver también

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double, double) {#addpoint_3}

Agrega un punto al final de la línea.

```csharp
public void AddPoint(double x, double y, double z, double m)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| x | Double | El valor para la coordenada X. |
| y | Double | El valor para la coordenada Y. |
| z | Double | El valor para la coordenada Z. |
| m | Double | El valor para la coordenada M. |

### Ver también

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


