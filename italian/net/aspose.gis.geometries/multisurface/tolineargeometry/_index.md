---
title: "MultiSurface.ToLinearGeometry"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo MultiSurface. Ottiene una versione approssimativa o equivalente senza curve di questa geometria usando la tolleranza predefinita"
type: docs
weight: 60
url: /it/net/aspose.gis.geometries/multisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_4}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` predefinita.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Valore di ritorno

Un [`IMultiPolygon`](../../imultipolygon/) che approssima o è equivalente a questo [`IMultiSurface`](../../imultisurface/). Questo è l'equivalente di [`ToLinearGeometry`](../../imultisurface/tolineargeometry/) con la `tolerance` predefinita. Il valore della `tolerance` predefinita dipende dal [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) di questa geometria:  Per SRS proiettato la tolleranza è 0.001 metri (nelle unità SRS)  Per SRS geografico la tolleranza è `1e-5` gradi (nelle unità SRS)  Per SRS sconosciuto la tolleranza è `1e-5` Per ulteriori dettagli su quali trasformazioni vengono applicate, consultare la specifica di [`ToLinearGeometry`](../../imultisurface/tolineargeometry/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_5}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` specificata.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tolleranza | Double | La `tolerance` da utilizzare. Il risultato è garantito essere inferiore a `tolerance` rispetto alla geometria curva, a meno che il numero di punti necessario per linearizzare la geometria superi il massimo per quadrante, attualmente pari a 10000 punti. |

### Valore di ritorno

Un [`IMultiPolygon`](../../imultipolygon/) che approssima o è equivalente a questo [`IMultiSurface`](../../imultisurface/):  Se questo oggetto è già un [`IMultiPolygon`](../../imultipolygon/) il risultato è equivalente a questo oggetto. Se questo oggetto non è un [`IMultiPolygon`](../../imultipolygon/) - tutte le superfici vengono linearizzate e viene creato un nuovo `IMultiPolygon`.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` è minore o uguale a `0`. |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)


