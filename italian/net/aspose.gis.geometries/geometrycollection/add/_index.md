---
title: "GeometryCollection.Add"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo GeometryCollection. Aggiunge la geometria specificata alla collezione"
type: docs
weight: 110
url: /it/net/aspose.gis.geometries/geometrycollection/add/
---
## GeometryCollection.Add method

Aggiunge la geometria specificata alla collezione.

```csharp
public void Add(IGeometry geometry)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| geometria | IGeometry | La geometria da aggiungere. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | La collezione non accetta geometrie di questo tipo. |
| ArgumentException | Il [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) di questa geometria e il [`SpatialReferenceSystem`](../spatialreferencesystem/) dell'argomento non sono entrambi `null` e non sono uguali tra loro. |

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


