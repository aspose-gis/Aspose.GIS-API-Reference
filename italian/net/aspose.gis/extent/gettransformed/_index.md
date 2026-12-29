---
title: "Extent.GetTransformed"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Extent. Restituisce una nuova estensione nel SpatialReferenceSystem specificato che contiene questa estensione."
type: docs
weight: 150
url: /it/net/aspose.gis/extent/gettransformed/
---
## Extent.GetTransformed method

Restituisce una nuova estensione nel [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) specificato che contiene questa estensione.

```csharp
public Extent GetTransformed(SpatialReferenceSystem targetSrs)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) da trasformare. |

### Valore di ritorno

Il risultato della trasformazione di questa estensione nel SRS specificato.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| NotSupportedException | La trasformazione al SRS fornito non è supportata. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Trasformazione fallita. |
| InvalidOperationException | [`SpatialReferenceSystem`](../spatialreferencesystem/) di questa estensione è `null`. |

### Vedi anche

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


