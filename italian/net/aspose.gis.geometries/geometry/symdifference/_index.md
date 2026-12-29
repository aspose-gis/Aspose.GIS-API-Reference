---
title: "Geometry.SymDifference"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Costruisce una differenza simmetrica tra questa geometria e una geometria specificata"
type: docs
weight: 380
url: /it/net/aspose.gis.geometries/geometry/symdifference/
---
## Geometry.SymDifference method

Crea una differenza simmetrica tra questa geometria e una geometria specificata.

```csharp
public IGeometry SymDifference(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria con cui calcolare la differenza simmetrica. |

### Valore di ritorno

Una geometria che rappresenta la differenza simmetrica tra questa geometria e un argomento. La geometria risultante contiene l'insieme di punti presente in una delle geometrie ma non presente in entrambe.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | *other* è `null`. |
| ArgumentException | Una delle geometrie è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) delle geometrie non sono equivalenti. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


