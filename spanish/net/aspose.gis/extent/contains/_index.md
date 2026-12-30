---
title: "Extent.Contains"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Extent. Determina si esta extensión contiene una coordenada definida por los argumentos"
type: docs
weight: 120
url: /es/net/aspose.gis/extent/contains/
---
## Contains(double, double) {#contains_2}

Determina si esta extensión contiene una coordenada definida por los argumentos.

```csharp
public bool Contains(double x, double y)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| x | Double | X de la coordenada. |
| y | Double | Y de la coordenada. |

### Valor devuelto

Valor, que indica si la coordenada está dentro del cuadro delimitador.

## Observaciones

Las coordenadas ubicadas en los límites de este [`Extent`](../) se consideran contenidas por este [`Extent`](../).

### Ver también

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(Extent) {#contains}

Determina si esta extensión contiene el argumento.

```csharp
public bool Contains(Extent extent)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| extent | Extent | Otro extent. |

### Valor devuelto

Valor, que indica si esta extensión contiene el argumento.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de este extent y del argumento no son `null` y no son iguales entre sí. |

## Observaciones

Las coordenadas ubicadas en los límites de este [`Extent`](../) se consideran contenidas por este [`Extent`](../). Por esta razón, las extensiones iguales se consideran que se contienen mutuamente.

### Ver también

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(IGeometry) {#contains_1}

Determina si esta extensión contiene el argumento.

```csharp
public bool Contains(IGeometry geometry)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| geometría | IGeometry | Una geometría para probar la contención. |

### Valor devuelto

Valor, que indica si esta extensión contiene el argumento.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de este extent y del argumento no son `null` y no son iguales entre sí. |

## Observaciones

Las coordenadas ubicadas en los límites de este [`Extent`](../) se consideran contenidas por este [`Extent`](../).

### Ver también

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


