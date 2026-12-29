---
title: "Geometry.Within"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Determina se questa geometria è all'interno di un'estensione specificata"
type: docs
weight: 450
url: /it/net/aspose.gis.geometries/geometry/within/
---
## Within(Extent) {#within}

Determina se questa geometria è contenuta in un'estensione specificata.

```csharp
public bool Within(Extent extent)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| estensione | Estensione | L'estensione. |

### Valore di ritorno

`true` se questa geometria è all'interno dell'estensione; `false` altrimenti.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |

### Vedi anche

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

Determina se questa geometria è contenuta in una geometria specificata.

```csharp
public bool Within(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria. |

### Valore di ritorno

`true` se questa geometria è "spazialmente entro" un'altra geometria. `false` altrimenti.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Una delle geometrie è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) delle geometrie non sono equivalenti. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

## Osservazioni

Questo metodo verifica se una geometria è entro un'altra in termini della matrice di intersezione DE-9IM. Una geometria è entro un'altra, se un'altra geometria contiene ogni punto della geometria e gli interni delle geometrie si intersecano. Questo metodo è equivalente a:

```csharp
this.Relate(other, "T*F**F***");
```

Vedi la Specifica OpenGIS Simple Features per maggiori dettagli su DE-9IM e la relazione "spazialmente entro".

### Vedi anche

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


