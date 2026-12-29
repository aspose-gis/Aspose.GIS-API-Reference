---
title: "IGeometry.ToLinearGeometry"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo IGeometry. Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la tolleranza predefinita."
type: docs
weight: 350
url: /it/net/aspose.gis.geometries/igeometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` predefinita.

```csharp
public IGeometry ToLinearGeometry()
```

### Valore di ritorno

Una geometria che non contiene geometrie curve. È l'equivalente di `ToLinearGeometry` con la `tolerance` predefinita. La `tolerance` predefinita è definita dal [`SpatialReferenceSystem`](../spatialreferencesystem/) di questa geometria:  Per SRS proiettato la Tolleranza è 0,001 metri (nelle unità SRS)  Per SRS geografico la Tolleranza è `1e-5` gradi (nelle unità SRS)  Per SRS sconosciuto la Tolleranza è `1e-5` Per maggiori dettagli su quali trasformazioni vengono applicate, fare riferimento alla specifica `ToLinearGeometry`.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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

Una geometria che non contiene geometrie curve. Vengono applicate le seguenti trasformazioni: i CircularStrings sono linearizzati (trasformati in LineString con la *tolerance* specificata) i CompoundCurves sono uniti in `LineString`s i CurvePolygons sono trasformati in Polygons i MultiCurves sono trasformati in MultiLineStrings i MultiSurfaces sono trasformati in MultiPolygons  Di conseguenza, [`HasCurveGeometry`](../hascurvegeometry/) della geometria di output è `false`.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` è minore o uguale a `0`. |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


