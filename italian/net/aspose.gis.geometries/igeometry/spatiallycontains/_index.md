---
title: "IGeometry.SpatiallyContains"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo IGeometry. Determina se questa geometria contiene spazialmente una geometria specificata"
type: docs
weight: 310
url: /it/net/aspose.gis.geometries/igeometry/spatiallycontains/
---
## IGeometry.SpatiallyContains method

Determina se questa geometria contiene spazialmente una geometria specificata.

```csharp
public bool SpatiallyContains(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria. |

### Valore di ritorno

`true` se questa geometria "contiene spazialmente" un'altra geometria. `false` altrimenti.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Una delle geometrie è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) delle geometrie non è equivalente. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

## Osservazioni

Questo metodo verifica se una geometria contiene un'altra in termini di matrice di intersezione DE-9IM. Questo metodo è equivalente a:

```csharp
other.Within(this);
```

### Vedi anche

* method [Within](../within/)
* method [Covers](../covers/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


