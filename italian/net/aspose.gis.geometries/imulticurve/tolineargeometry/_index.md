---
title: "IMultiCurve.ToLinearGeometry"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "IMultiCurve metodo. Ottiene una versione approssimativa o equivalente noncurve di questa geometry usando la tolleranza predefinita"
type: docs
weight: 20
url: /it/net/aspose.gis.geometries/imulticurve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` predefinita.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Valore di ritorno

Un [`IMultiLineString`](../../imultilinestring/) che approssima o è equivalente a questo [`IMultiCurve`](../). Questo è l'equivalente di `ToLinearGeometry` con `tolerance` predefinita. Il valore predefinito di `tolerance` dipende da [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) di questa geometry:  Per SRS proiettato la tolleranza è 0.001 metri (nelle unità SRS)  Per SRS geografico la tolleranza è `1e-5` gradi (nelle unità SRS)  Per SRS sconosciuto la tolleranza è `1e-5` Per ulteriori dettagli su quali trasformazioni sono applicate, fare riferimento alla specifica `ToLinearGeometry`.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` specificata.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tolleranza | Double | La `tolerance` da utilizzare. Il risultato è garantito essere inferiore a `tolerance` rispetto alla geometria curva, a meno che il numero di punti necessario per linearizzare la geometria superi il massimo per quadrante, attualmente pari a 10000 punti. |

### Valore di ritorno

Una [`IMultiLineString`](../../imultilinestring/) che approssima o è equivalente a questo [`IMultiCurve`](../):  Se questo oggetto è [`IMultiLineString`](../../imultilinestring/) stesso, il risultato è equivalente a questo oggetto. Se questo oggetto non è [`IMultiLineString`](../../imultilinestring/) - tutte le curve sono linearizzate e viene creato un nuovo `IMultiLineString`

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` è minore o uguale a `0`. |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)


