---
title: "Extent.Intersects"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Extent. Determina si este extent intersecta con el argumento"
type: docs
weight: 190
url: /es/net/aspose.gis/extent/intersects/
---
## Intersects(Extent) {#intersects}

Determina si esta extensión intersecta con el argumento.

```csharp
public bool Intersects(Extent extent)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| extent | Extent | Otro extent. |

### Valor devuelto

Valor que indica si este extent intersecta con el argumento.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de este extent y del argumento no son `null` y no son iguales entre sí. |

### Ver también

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Determina si esta extensión intersecta con el argumento.

```csharp
public bool Intersects(IGeometry geometry)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| geometría | IGeometry | Una geometría para probar la intersección |

### Valor devuelto

Valor que indica si este extent intersecta con el argumento.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de este extent y del argumento no son `null` y no son iguales entre sí. |

### Ver también

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


