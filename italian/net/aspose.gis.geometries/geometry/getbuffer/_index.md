---
title: "Geometry.GetBuffer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Calcola una regione buffer attorno a questa geometria"
type: docs
weight: 210
url: /it/net/aspose.gis.geometries/geometry/getbuffer/
---
## Geometry.GetBuffer method

Calcola una zona buffer attorno a questa geometria.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| distance | Double | La larghezza della regione buffer. |
| quadrantSegments | Int32 | Numero di segmenti utilizzati per approssimare una curvatura di 90 gradi. Più grande è questo numero, migliore è l'approssimazione delle curve. Il valore predefinito è 30. |

### Valore di ritorno

Una geometria che rappresenta tutti i punti che si trovano entro una distanza specificata da questa geometria. Il tipo di risultato è oppure [`Null`](../null/), [`IPolygon`](../../ipolygon/) o [`IMultiPolygon`](../../imultipolygon/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Questa geometria è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentOutOfRangeException | I segmenti del quadrante sono minori o uguali a 0. |

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


