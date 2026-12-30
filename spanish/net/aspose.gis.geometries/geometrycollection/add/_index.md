---
title: "GeometryCollection.Add"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método GeometryCollection. Añade la geometría especificada a la colección"
type: docs
weight: 110
url: /es/net/aspose.gis.geometries/geometrycollection/add/
---
## GeometryCollection.Add method

Agrega la geometría especificada a la colección.

```csharp
public void Add(IGeometry geometry)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| geometría | IGeometry | La geometría a agregar. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | La colección no acepta geometrías de este tipo. |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de esta geometría y [`SpatialReferenceSystem`](../spatialreferencesystem/) del argumento no son `null` y no son iguales entre sí.` |

### Ver también

* interface [IGeometry](../../igeometry/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


