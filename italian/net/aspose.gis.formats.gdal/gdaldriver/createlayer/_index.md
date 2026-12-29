---
title: "GdalDriver.CreateLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo GdalDriver. Crea un layer e lo apre per aggiungere nuove feature"
type: docs
weight: 40
url: /it/net/aspose.gis.formats.gdal/gdaldriver/createlayer/
---
## GdalDriver.CreateLayer method

Crea un layer e lo apre per aggiungere nuove feature.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Il layer esiste già. |
| NotSupportedException | Il sistema di riferimento spaziale non è supportato dal driver. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GdalDriver](../)
* namespace [Aspose.Gis.Formats.GDAL](../../gdaldriver/)
* assembly [Aspose.GIS](../../../)


