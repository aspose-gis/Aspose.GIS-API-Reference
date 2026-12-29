---
title: "SpatialReferenceSystem.CreateTransformationTo"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo SpatialReferenceSystem. Crea una trasformazione da questo SpatialReferenceSystem a un altro SpatialReferenceSystem"
type: docs
weight: 180
url: /it/net/aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/
---
## SpatialReferenceSystem.CreateTransformationTo method

Crea una trasformazione da questo `SpatialReferenceSystem` a un altro `SpatialReferenceSystem`.

```csharp
public SpatialReferenceSystemTransformation CreateTransformationTo(SpatialReferenceSystem targetSrs)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Un altro `SpatialReferenceSystem`. |

### Valore di ritorno

Trasformazione da questo `SpatialReferenceSystem` a un altro `SpatialReferenceSystem`.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| NotSupportedException | La trasformazione tra questo `SpatialReferenceSystem` e l'argomento non è supportata. Questo può accadere perché una delle proiezioni non è supportata, o uno dei sistemi è [`VerticalSpatialReferenceSystem`](../../verticalspatialreferencesystem/) o [`LocalSpatialReferenceSystem`](../../localspatialreferencesystem/). |
| [TransformationException](../../transformationexception/) | La trasformazione non è stata creata a causa di parametri errati all'interno di `SpatialReferenceSystem`. |

### Vedi anche

* method [TryCreateTransformationTo](../trycreatetransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


