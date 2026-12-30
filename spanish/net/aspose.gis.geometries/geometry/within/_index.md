---
title: "Geometry.Within"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Determina si esta geometría está dentro de una extensión especificada"
type: docs
weight: 450
url: /es/net/aspose.gis.geometries/geometry/within/
---
## Within(Extent) {#within}

Determina si esta geometría está dentro de una extensión especificada.

```csharp
public bool Within(Extent extent)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| extent | Extent | El extent. |

### Valor devuelto

`true` si esta geometría está dentro de la extensión; `false` de lo contrario.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |

### Ver también

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

Determina si esta geometría está dentro de una geometría especificada.

```csharp
public bool Within(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría. |

### Valor devuelto

`true` si esta geometría está "spatially within" de otra geometría. `false` de lo contrario.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | Una de las geometrías es inválida de tal manera que la operación no puede completarse. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de las geometrías no son equivalentes. Puede usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método prueba si una geometría está dentro de otra en términos de la matriz de intersección DE-9IM. Una geometría está dentro de otra, si la otra geometría contiene cada punto de la geometría y los interiores de las geometrías se intersectan. Este método es equivalente a:

```csharp
this.Relate(other, "T*F**F***");
```

Consulte la OpenGIS Simple Features Specification para obtener más detalles sobre DE-9IM y la relación "spatially within".

### Ver también

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


