---
title: "TopoJsonDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo TopoJsonDriver. Determina se il sistema di riferimento spaziale specificato è supportato dal driver"
type: docs
weight: 60
url: /it/net/aspose.gis.formats.topojson/topojsondriver/supportsspatialreferencesystem/
---
## TopoJsonDriver.SupportsSpatialReferenceSystem method

Determina se il sistema di riferimento spaziale specificato è supportato dal driver.

```csharp
public override bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Valore booleano, che indica se il sistema di riferimento spaziale specificato è supportato dal driver.

## Osservazioni

Per TopoJSON, l'unico sistema di riferimento spaziale supportato è 'null', poiché non esiste un modo per memorizzare le informazioni sul sistema di riferimento spaziale in un file TopoJSON e la specifica TopoJSON non specifica quale sia il sistema di riferimento spaziale delle geometrie in un file TopoJSON.

### Vedi anche

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)


