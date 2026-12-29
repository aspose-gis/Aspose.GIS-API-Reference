---
title: "Geometry.Disjoint"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Determina se questa geometria è disgiunta da una geometria specificata."
type: docs
weight: 190
url: /it/net/aspose.gis.geometries/geometry/disjoint/
---
## Geometry.Disjoint method

Determina se questa geometria è disgiunta da una geometria specificata.

```csharp
public bool Disjoint(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria. |

### Valore di ritorno

`true` se questa geometria è "spazialmente disgiunta" da un'altra geometria. `false` altrimenti.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Una delle geometrie è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) delle geometrie non sono equivalenti. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

## Osservazioni

Questo metodo verifica se le geometrie sono disgiunte in termini di matrice di intersezione DE-9IM. In pratica, verifica che due geometrie non abbiano punti in comune. Questo metodo è equivalente a:

```csharp
this.Relate(other, "FF*FF****");
```

Vedi la Specifica OpenGIS Simple Features per maggiori dettagli su DE-9IM.

### Vedi anche

* method [Intersects](../../igeometry/intersects/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


