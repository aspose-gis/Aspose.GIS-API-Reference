---
title: "Extent.Grow"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Extent. Amplía este extent para que incluya el argumento"
type: docs
weight: 160
url: /es/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

Amplía esta extensión para que incluya el argumento.

```csharp
public void Grow(Extent extent)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| extent | Extent | Otro extent. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de este extent y del argumento no son `null` y no son iguales entre sí. |

## Observaciones

Si [`SpatialReferenceSystem`](../spatialreferencesystem/) de este SRS es `null`, entonces se actualiza con el SRS del argumento.

### Ver también

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

Amplía esta extensión para que incluya el punto especificado.

```csharp
public void Grow(double x, double y)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| x | Double | Coordenada X a incluir. |
| y | Double | Coordenada Y a incluir. |

### Ver también

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


