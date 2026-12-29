---
title: "Geometry.Relate"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Determina se la matrice di intersezione DE9IM di questa geometria e di una geometria specificata corrisponde al modello fornito"
type: docs
weight: 300
url: /it/net/aspose.gis.geometries/geometry/relate/
---
## Geometry.Relate method

Determina se la matrice di intersezione DE-9IM di questa geometria e di una geometria specificata corrisponde al modello fornito.

```csharp
public bool Relate(IGeometry other, string intersectionPatternMatrix)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria. |
| intersectionPatternMatrix | String | Un modello con cui confrontare. Questa dovrebbe essere una stringa di lunghezza pari a 9. Ogni carattere della stringa rappresenta la dimensione prevista di un'intersezione: carattere 0 - tra gli interni delle geometrie. carattere 1 - tra l'interno di questa geometria e il bordo di un'altra geometria. carattere 2 - tra l'interno di questa geometria e l'esterno di un'altra geometria. carattere 3 - tra il bordo di questa geometria e l'interno di un'altra geometria. carattere 4 - tra i bordi delle geometrie. carattere 5 - tra il bordo di questa geometria e l'esterno di un'altra geometria. carattere 6 - tra l'esterno di questa geometria e l'interno di un'altra geometria. carattere 7 - tra l'esterno di questa geometria e il bordo di un'altra geometria. carattere 8 - tra gli esterni delle geometrie. I possibili valori di ciascun carattere sono: * - qualsiasi valore;F - nessuna intersezione;T - qualsiasi intersezione;0 - intersezione di punto (es. punto condiviso);1 - intersezione di linea (es. segmento di linea condiviso);2 - intersezione di area (es. parte di poligono condivisa); Ad esempio, un modello di intersezione "F0*******" indica che non dovrebbe esserci intersezione tra gli interni delle geometrie e che l'intersezione tra i bordi delle geometrie deve essere un punto. Vedi la Specifica OpenGIS Simple Features per ulteriori dettagli sul modello della matrice di intersezione. |

### Valore di ritorno

`true` se questa matrice di intersezione corrisponde al modello; `false` altrimenti.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | *other* è `null`. |
| ArgumentException | Una delle geometrie è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) delle geometrie non sono equivalenti. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

## Osservazioni

Questo metodo costruisce la matrice di intersezione DE-9IM e la confronta con il modello. Vedi la OpenGIS Simple Features Specification per maggiori dettagli sulla matrice di intersezione DE-9IM.

## Esempi

Il seguente codice:

```csharp
geometry.Relate(other, "T*F**FFF*");
```

rileverà se le geometrie sono spazialmente uguali.

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


