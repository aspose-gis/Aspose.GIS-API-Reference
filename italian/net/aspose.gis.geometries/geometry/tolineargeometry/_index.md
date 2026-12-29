---
title: "Geometry.ToLinearGeometry"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Ottiene una versione approssimativa o equivalente senza curve di questa geometria usando la tolleranza predefinita"
type: docs
weight: 400
url: /it/net/aspose.gis.geometries/geometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` predefinita.

```csharp
public IGeometry ToLinearGeometry()
```

### Valore di ritorno

Una geometria che non contiene geometrie curve. Questa è l'equivalente di [`ToLinearGeometry`](../../igeometry/tolineargeometry/) con la `tolerance` predefinita. La `tolerance` predefinita è definita da [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) di questa geometria:  Per SRS proiettato la tolleranza è 0,001 metri (nelle unità SRS)  Per SRS geografico la tolleranza è `1e-5` gradi (nelle unità SRS)  Per SRS sconosciuto la tolleranza è `1e-5` Per ulteriori dettagli su quali trasformazioni vengono applicate, fare riferimento alla specifica di [`ToLinearGeometry`](../../igeometry/tolineargeometry/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` specificata.

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tolleranza | Double | La `tolerance` da utilizzare. Il risultato è garantito essere inferiore a `tolerance` rispetto alla geometria curva, a meno che il numero di punti necessario per linearizzare la geometria superi il massimo per quadrante, attualmente pari a 10000 punti. |

### Valore di ritorno

Una geometria che non contiene geometrie curve. Vengono applicate le seguenti trasformazioni: i CircularStrings sono linearizzati (trasformati in LineStrings con la *tolerance* specificata) i CompoundCurves sono uniti in `LineString`s i CurvePolygons sono trasformati in Polygons i MultiCurves sono trasformati in MultiLineStrings i MultiSurfaces sono trasformati in MultiPolygons  Di conseguenza, [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) della geometria di output è `false`.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` è minore o uguale a `0`. |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


