---
title: "Curve.ToLinearGeometry"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Curve method. Ottiene una versione approssimativa o equivalente non curva di questa geometria usando la tolleranza predefinita"
type: docs
weight: 70
url: /it/net/aspose.gis.geometries/curve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` predefinita.

```csharp
public ILineString ToLinearGeometry()
```

### Valore di ritorno

Una [`ILineString`](../../ilinestring/) che approssima o è equivalente a questa curva. Questa è l'equivalente di [`ToLinearGeometry`](../../icurve/tolineargeometry/) con `tolerance` predefinito. Il valore di `tolerance` predefinito dipende da [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) di questa geometria:  Per SRS proiettato la tolleranza è 0,001 metri (nelle unità SRS)  Per SRS geografico la tolleranza è `1e-5` gradi (nelle unità SRS)  Per SRS sconosciuto la tolleranza è `1e-5` Per ulteriori dettagli su quali trasformazioni vengono applicate, fare riferimento alla specifica di [`ToLinearGeometry`](../../icurve/tolineargeometry/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` specificata.

```csharp
public ILineString ToLinearGeometry(double tolerance)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tolleranza | Double | La `tolerance` da utilizzare. Il risultato è garantito essere inferiore a `tolerance` rispetto alla geometria curva, a meno che il numero di punti necessario per linearizzare la geometria superi il massimo per quadrante, attualmente pari a 10000 punti. |

### Valore di ritorno

Una [`ILineString`](../../ilinestring/) che approssima o è equivalente a questa curva:  Se questo oggetto è [`ILineString`](../../ilinestring/) stesso, il risultato è equivalente a questo oggetto. Se questo oggetto è [`ICircularString`](../../icircularstring/), il risultato è la stringa circolare linearizzata con la *tolerance* specificata. Se questo oggetto è [`ICompoundCurve`](../../icompoundcurve/), tutte le curve vengono linearizzate e poi unite in una [`ILineString`](../../ilinestring/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` è minore o uguale a `0`. |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)


