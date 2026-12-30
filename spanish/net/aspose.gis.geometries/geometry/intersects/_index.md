---
title: "Geometry.Intersects"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Determina si esta geometría intersecta un extent especificado"
type: docs
weight: 280
url: /es/net/aspose.gis.geometries/geometry/intersects/
---
## Intersects(Extent) {#intersects}

Determina si esta geometría intersecta una extensión especificada.

```csharp
public bool Intersects(Extent extent)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| extent | Extent | El extent. |

### Valor devuelto

`true` si esta geometría intersecta la extensión; `false` de lo contrario.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |

### Ver también

* method [Intersects](../../../aspose.gis/extent/intersects/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Determina si esta geometría y una geometría especificada intersectan.

```csharp
public bool Intersects(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría. |

### Valor devuelto

`true` si esta geometría "intersecta espacialmente" otra geometría. `false` de lo contrario.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | Una de las geometrías es inválida de tal manera que la operación no puede completarse. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de las geometrías no son equivalentes. Puede usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método es equivalente a:

```csharp
!this.Disjoint(other);
```

Esta es la negación de [`Disjoint`](../../igeometry/disjoint/). Ver [`Disjoint`](../../igeometry/disjoint/) para más detalles.

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


