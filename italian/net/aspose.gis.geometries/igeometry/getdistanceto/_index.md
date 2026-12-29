---
title: "IGeometry.GetDistanceTo"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo IGeometry. Calcola la distanza minima tra questa geometria e una geometria specificata"
type: docs
weight: 230
url: /it/net/aspose.gis.geometries/igeometry/getdistanceto/
---
## IGeometry.GetDistanceTo method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) delle geometrie non è equivalente. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

### Vedi anche

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


