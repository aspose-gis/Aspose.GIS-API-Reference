---
title: "Geometry.Overlaps"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Determina se questa geometria si sovrappone a una geometria specificata"
type: docs
weight: 290
url: /it/net/aspose.gis.geometries/geometry/overlaps/
---
## Geometry.Overlaps method

Determina se questa geometria si sovrappone a una geometria specificata.

```csharp
public bool Overlaps(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria. |

### Valore di ritorno

`true` se questa geometria "spatially overlaps" un'altra geometria. `false` altrimenti.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Una delle geometrie è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) delle geometrie non sono equivalenti. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

## Osservazioni

Questo metodo verifica se le geometrie si sovrappongono in termini di matrice di intersezione DE-9IM. Due geometrie si sovrappongono se hanno alcuni, ma non tutti, i punti interni in comune e l'intersezione delle geometrie ha la stessa dimensione delle geometrie stesse. Per due geometrie Point o due geometrie Surface questo metodo è equivalente a:

```csharp
this.Relate(other, "T*T***T**");
```

Per due geometrie Line questo metodo è equivalente a:

```csharp
this.Relate(other, "1*T***T**");
```

Per due geometrie con [`Dimension`](../../igeometry/dimension/) non uguale, questo metodo restituisce sempre `false`. Consultare la Specifica OpenGIS Simple Features per ulteriori dettagli su DE-9IM e sulla relazione "spatially overlaps".

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


