---
title: "Surface.ToLinearGeometry"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Surface. Ottiene una versione approssimativa o equivalente non curva di questa geometria usando la tolleranza predefinita"
type: docs
weight: 40
url: /it/net/aspose.gis.geometries/surface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` predefinita.

```csharp
public IPolygon ToLinearGeometry()
```

### Valore di ritorno

Un [`IPolygon`](../../ipolygon/) che approssima o è equivalente a questo `ISurface`. Questo è l'equivalente di [`ToLinearGeometry`](../../isurface/tolineargeometry/) con la `tolerance` predefinita. Il valore predefinito della `tolerance` dipende da [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) di questa geometria:  Per SRS proiettato la tolleranza è 0,001 metri (nelle unità SRS)  Per SRS geografico la tolleranza è `1e-5` gradi (nelle unità SRS)  Per SRS sconosciuto la tolleranza è `1e-5` Per ulteriori dettagli su quali trasformazioni vengono applicate, fare riferimento alla specifica di [`ToLinearGeometry`](../../isurface/tolineargeometry/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` specificata.

```csharp
public IPolygon ToLinearGeometry(double tolerance)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tolleranza | Double | La `tolerance` da utilizzare. Il risultato è garantito essere inferiore a `tolerance` rispetto alla geometria curva, a meno che il numero di punti necessario per linearizzare la geometria superi il massimo per quadrante, attualmente pari a 10000 punti. |

### Valore di ritorno

Un [`IPolygon`](../../ipolygon/) che approssima o è equivalente a questo `ISurface`:  Se questo oggetto è già un [`IPolygon`](../../ipolygon/) il risultato è equivalente a questo oggetto Se questo oggetto non è un [`IPolygon`](../../ipolygon/) viene linearizzato e viene creato un [`IPolygon`](../../ipolygon/)

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` è minore o uguale a `0`. |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)


