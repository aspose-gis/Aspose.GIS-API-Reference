---
title: "SpatialReferenceSystemTransformation.Transform"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo SpatialReferenceSystemTransformation. Trasforma la geometria dal sistema di riferimento spaziale di origine al sistema di riferimento spaziale di destinazione"
type: docs
weight: 40
url: /it/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/transform/
---
## SpatialReferenceSystemTransformation.Transform method

Trasforma la geometria dal sistema di riferimento spaziale di origine al sistema di riferimento spaziale di destinazione.

```csharp
public Geometry Transform(IGeometry geometry)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| geometria | IGeometry | Geometria da trasformare. |

### Valore di ritorno

Nuova geometria nel sistema di riferimento spaziale di destinazione.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | La geometria è `null`. |
| ArgumentException | Le geometrie [`SpatialReferenceSystem`](../../../aspose.gis.geometries/igeometry/spatialreferencesystem/) non è `null` e non è equivalente a [`Source`](../source/) |
| [TransformationException](../../transformationexception/) | Trasformazione fallita. |

### Vedi anche

* class [Geometry](../../../aspose.gis.geometries/geometry/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)


