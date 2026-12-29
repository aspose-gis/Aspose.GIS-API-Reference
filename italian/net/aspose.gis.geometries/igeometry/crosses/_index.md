---
title: "IGeometry.Crosses"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "IGeometry metodo. Determina se questa geometria e una geometria specificata si intersecano"
type: docs
weight: 160
url: /it/net/aspose.gis.geometries/igeometry/crosses/
---
## IGeometry.Crosses method

Determina se questa geometria e una geometria specificata si intersecano.

```csharp
public bool Crosses(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria. |

### Valore di ritorno

`true` se questa geometria "incrocia spazialmente" un'altra geometria. `false` altrimenti.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Una delle geometrie è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) delle geometrie non è equivalente. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

## Osservazioni

Questo metodo verifica se le geometrie si incrociano in termini di matrice di intersezione DE-9IM. Due geometrie si incrociano se hanno alcuni, ma non tutti, i punti interni in comune e la dimensione dell'intersezione è inferiore alla dimensione di almeno una delle geometrie. Cioè: due [`LineString`](../../linestring/) si incrociano se formano una lettera 'X', una LineString e un [`Polygon`](../../polygon/) si incrociano se la LineString attraversa l'interno di un Polygon. Vedi la OpenGIS Simple Features Specification per maggiori dettagli su DE-9IM e la relazione "spatially crosses".

### Vedi anche

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


