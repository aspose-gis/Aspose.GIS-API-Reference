---
title: "SpatialReferenceSystem.TryCreateTransformationTo"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo SpatialReferenceSystem. Crea una trasformazione da questo SpatialReferenceSystem a un altro SpatialReferenceSystem"
type: docs
weight: 230
url: /it/net/aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/
---
## SpatialReferenceSystem.TryCreateTransformationTo method

Crea una trasformazione da questo `SpatialReferenceSystem` a un altro `SpatialReferenceSystem`.

```csharp
public bool TryCreateTransformationTo(SpatialReferenceSystem targetSrs, 
    out SpatialReferenceSystemTransformation value)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Un altro `SpatialReferenceSystem`. |
| valore | SpatialReferenceSystemTransformation& | Quando questo metodo restituisce `true`, contiene una trasformazione; altrimenti, contiene `null`. |

### Valore di ritorno

Trasformazione da questo `SpatialReferenceSystem` a un altro `SpatialReferenceSystem`.

`true` se la trasformazione è stata creata con successo; `false` altrimenti.

### Vedi anche

* method [CreateTransformationTo](../createtransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


