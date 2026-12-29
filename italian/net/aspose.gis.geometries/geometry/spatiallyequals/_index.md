---
title: "Geometry.SpatiallyEquals"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Determina se questa geometria è spazialmente uguale a una geometria specificata"
type: docs
weight: 370
url: /it/net/aspose.gis.geometries/geometry/spatiallyequals/
---
## Geometry.SpatiallyEquals method

Determina se questa geometria è spazialmente uguale a una geometria specificata.

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria. |

### Valore di ritorno

`true` se questa geometria "spazialmente uguale" alla geometria specificata. `false` altrimenti.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Una delle geometrie è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) delle geometrie non sono equivalenti. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

## Osservazioni

Questo metodo verifica l'uguaglianza in termini di matrice di intersezione DE-9IM. Non dipende dall'ordine dei componenti (ad es. ordine degli anelli interni in un poligono), valori Z e M. In sostanza, verifica che due geometrie occupino lo stesso "spazio" quando proiettate su uno spazio bidimensionale. Questo metodo è equivalente a:

```csharp
this.Relate(other, "T*F**FFF*");
```

Vedi la Specifica OpenGIS Simple Features per maggiori dettagli su DE-9IM.

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


