---
title: "Geometry.Covers"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Determina se questa geometria copre una geometria specificata"
type: docs
weight: 160
url: /it/net/aspose.gis.geometries/geometry/covers/
---
## Geometry.Covers method

Determina se questa geometria copre una geometria specificata.

```csharp
public bool Covers(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria. |

### Valore di ritorno

`true` se questa geometria "spazialmente copre" un'altra geometria. `false` altrimenti.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Una delle geometrie è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) delle geometrie non sono equivalenti. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

## Osservazioni

Questo metodo verifica se una geometria copre un'altra in termini di matrice di intersezione DE-9IM. Una geometria copre un'altra se contiene ogni punto dell'altra geometria. Questo metodo è simile a [`SpatiallyContains`](../../igeometry/spatiallycontains/), ma restituisce `true` più spesso, poiché non distingue tra punti interni e di confine. Quindi, se la geometria A si trova sul confine della geometria B, [`SpatiallyContains`](../../igeometry/spatiallycontains/) restituisce `false`, mentre questo metodo restituisce `true`. Questo metodo è equivalente a:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Vedi anche

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


