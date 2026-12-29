---
title: "Geometry.GetDistanceTo"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Calcola la distanza minima tra questa geometria e una geometria specificata"
type: docs
weight: 240
url: /it/net/aspose.gis.geometries/geometry/getdistanceto/
---
## Geometry.GetDistanceTo method

Calcola la distanza minima tra questa geometria e una geometria specificata.

```csharp
public double GetDistanceTo(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria verso cui trovare la distanza. |

### Valore di ritorno

Se entrambe le geometrie non sono [`IsEmpty`](../isempty/) - viene restituita la distanza tra i punti più vicini delle geometrie. Se almeno una geometria è vuota viene restituito -1.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) delle geometrie non sono equivalenti. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


