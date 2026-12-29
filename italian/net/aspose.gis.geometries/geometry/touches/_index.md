---
title: "Geometry.Touches"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Determina se questa geometria e una geometria specificata si toccano"
type: docs
weight: 430
url: /it/net/aspose.gis.geometries/geometry/touches/
---
## Geometry.Touches method

Determina se questa geometria e una geometria specificata si toccano.

```csharp
public bool Touches(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria. |

### Valore di ritorno

`true` se questa geometria "spazialmente tocca" un'altra geometria. `false` altrimenti.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Una delle geometrie è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) delle geometrie non sono equivalenti. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

## Osservazioni

Questo metodo verifica se le geometrie si toccano tra loro in termini di matrice di intersezione DE-9IM. Due geometrie si toccano se hanno almeno un punto di confine in comune, ma nessun punto interno. Cioè: due [`LineString`](../../linestring/) si toccano se condividono un punto finale, ma non condividono un segmento, due poligoni si toccano se condividono parte di un anello esterno o interno, ma i loro interni non si sovrappongono. Questo metodo è equivalente a:

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

Vedi la Specifica OpenGIS Simple Features per maggiori dettagli su DE-9IM e la relazione "spatially touches".

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


