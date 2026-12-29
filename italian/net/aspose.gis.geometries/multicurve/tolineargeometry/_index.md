---
title: "MultiCurve.ToLinearGeometry"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo MultiCurve. Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la tolleranza specificata"
type: docs
weight: 70
url: /it/net/aspose.gis.geometries/multicurve/tolineargeometry/
---
## ToLinearGeometry(double) {#tolineargeometry_5}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` specificata.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tolleranza | Double | La `tolerance` da utilizzare. Il risultato è garantito essere inferiore a `tolerance` rispetto alla geometria curva, a meno che il numero di punti necessario per linearizzare la geometria superi il massimo per quadrante, attualmente pari a 10000 punti. |

### Valore di ritorno

Un [`IMultiLineString`](../../imultilinestring/) che approssima o è equivalente a questo [`IMultiCurve`](../../imulticurve/):  Se questo oggetto è già un [`IMultiLineString`](../../imultilinestring/) il risultato è equivalente a questo oggetto Se questo oggetto non è un [`IMultiLineString`](../../imultilinestring/) - tutte le curve sono linearizzate e viene creato un nuovo `IMultiLineString`

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` è minore o uguale a `0`. |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry() {#tolineargeometry_4}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` predefinita.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Valore di ritorno

Un [`IMultiLineString`](../../imultilinestring/) che approssima o è equivalente a questo [`IMultiCurve`](../../imulticurve/). Questo è l'equivalente di [`ToLinearGeometry`](../../imulticurve/tolineargeometry/) con la `tolerance` predefinita. Il valore predefinito della `tolerance` dipende da [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) di questa geometria:  Per SRS proiettato la tolleranza è 0.001 metri (nelle unità SRS)  Per SRS geografico la tolleranza è `1e-5` gradi (nelle unità SRS)  Per SRS sconosciuto la tolleranza è `1e-5` Per ulteriori dettagli su quali trasformazioni vengono applicate, fare riferimento alla specifica di [`ToLinearGeometry`](../../imulticurve/tolineargeometry/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)


