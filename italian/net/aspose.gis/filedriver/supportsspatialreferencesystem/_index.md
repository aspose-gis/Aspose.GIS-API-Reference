---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo FileDriver. Determina se il sistema di riferimento spaziale specificato è supportato dal driver"
type: docs
weight: 100
url: /it/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

Determina se il sistema di riferimento spaziale specificato è supportato dal driver.

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Valore booleano, che indica se il sistema di riferimento spaziale specificato è supportato dal driver. `null` è considerato supportato da qualsiasi driver.

## Osservazioni

Se il sistema di riferimento spaziale non è supportato e lo passi al metodo [`CreateLayer`](../createlayer/), verrà sollevata una NotSupportedException.

### Vedi anche

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


