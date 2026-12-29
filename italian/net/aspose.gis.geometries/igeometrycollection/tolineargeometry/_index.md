---
title: "IGeometryCollection.ToLinearGeometry"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo IGeometryCollection. Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la tolleranza predefinita."
type: docs
weight: 60
url: /it/net/aspose.gis.geometries/igeometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` predefinita.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Valore di ritorno

Una geometria che non contiene geometrie a curva. Questa è l'equivalente di `ToLinearGeometry` con `tolerance` predefinito. Il valore di `tolerance` predefinito dipende da [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) di questa geometria:  Per SRS proiettato la tolleranza è 0,001 metri (nelle unità SRS)  Per SRS geografico la tolleranza è `1e-5` gradi (nelle unità SRS)  Per SRS sconosciuto la tolleranza è `1e-5` Per ulteriori dettagli su quali trasformazioni vengono applicate, fare riferimento alla specifica di `ToLinearGeometry`.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` specificata.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tolleranza | Double | La `tolerance` da utilizzare. Il risultato è garantito essere inferiore a `tolerance` rispetto alla geometria curva, a meno che il numero di punti necessario per linearizzare la geometria superi il massimo per quadrante, attualmente pari a 10000 punti. |

### Valore di ritorno

Una geometria che non contiene geometrie curve. Vengono applicate le seguenti trasformazioni: i CircularStrings vengono linearizzati (trasformati in LineString con la *tolerance* specificata) i CompoundCurves vengono uniti in `LineString` i CurvePolygons vengono trasformati in Poligoni i MultiCurves vengono trasformati in MultiCurves i MultiSurfaces vengono trasformati in MultiPoligoni  Di conseguenza, [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) della geometria di output è `false`.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` è minore o uguale a `0`. |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |

### Vedi anche

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)


