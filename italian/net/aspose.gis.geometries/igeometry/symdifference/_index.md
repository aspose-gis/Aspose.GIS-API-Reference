---
title: "IGeometry.SymDifference"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo IGeometry. Costruisce una differenza simmetrica tra questa geometria e una geometria specificata"
type: docs
weight: 330
url: /it/net/aspose.gis.geometries/igeometry/symdifference/
---
## IGeometry.SymDifference method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) delle geometrie non è equivalente. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

### Vedi anche

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


