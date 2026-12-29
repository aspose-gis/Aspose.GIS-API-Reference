---
title: "IGeometry.Union"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo IGeometry. Unisce questa geometria con una geometria specificata"
type: docs
weight: 370
url: /it/net/aspose.gis.geometries/igeometry/union/
---
## IGeometry.Union method

Unisce questa geometria e una geometria specificata.

```csharp
public IGeometry Union(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria con cui unire. |

### Valore di ritorno

Una geometria che rappresenta l'unione di questa geometria e di un argomento. La geometria risultante contiene l'insieme di punti presente in questa geometria o nell'argomento.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | *other* è `null`. |
| ArgumentException | Una delle geometrie è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) delle geometrie non è equivalente. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

### Vedi anche

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


