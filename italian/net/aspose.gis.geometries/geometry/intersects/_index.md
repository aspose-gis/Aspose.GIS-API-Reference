---
title: "Geometry.Intersects"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Determina se questa geometria interseca un'estensione specificata"
type: docs
weight: 280
url: /it/net/aspose.gis.geometries/geometry/intersects/
---
## Intersects(Extent) {#intersects}

Determina se questa geometria interseca un'estensione specificata.

```csharp
public bool Intersects(Extent extent)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| estensione | Estensione | L'estensione. |

### Valore di ritorno

`true` se questa geometria interseca l'estensione; `false` altrimenti.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |

### Vedi anche

* method [Intersects](../../../aspose.gis/extent/intersects/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Determina se questa geometria e una geometria specificata si intersecano.

```csharp
public bool Intersects(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria. |

### Valore di ritorno

`true` se questa geometria "interseca spazialmente" un'altra geometria. `false` altrimenti.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Una delle geometrie è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) delle geometrie non sono equivalenti. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

## Osservazioni

Questo metodo è equivalente a:

```csharp
!this.Disjoint(other);
```

Questa è la negazione di [`Disjoint`](../../igeometry/disjoint/). Vedi [`Disjoint`](../../igeometry/disjoint/) per maggiori dettagli.

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


