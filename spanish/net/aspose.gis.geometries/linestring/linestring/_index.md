---
title: "LineString.LineString"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Constructor LineString. Inicializa una nueva instancia de la clase LineString"
type: docs
weight: 10
url: /es/net/aspose.gis.geometries/linestring/linestring/
---
## LineString() {#constructor}

Inicializa una nueva instancia de la clase [`LineString`](../).

```csharp
public LineString()
```

### Ver también

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## LineString(IEnumerable&lt;IPoint&gt;) {#constructor_2}

Inicializa una nueva instancia de la clase [`LineString`](../).

```csharp
public LineString(IEnumerable<IPoint> collection)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| colección | IEnumerable`1 | La colección de puntos. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | Cualquier punto está vacío (su [`IsEmpty`](../../igeometry/isempty/) es `true`). |

### Ver también

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## LineString(ILineString) {#constructor_1}

Inicializa una nueva instancia de la clase [`LineString`](../).

```csharp
public LineString(ILineString other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | ILineString | La otra línea de la cual copiar datos. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |

### Ver también

* interface [ILineString](../../ilinestring/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


