---
title: "Extent.Grow"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Extent. Allarga questa estensione in modo che includa l'argomento."
type: docs
weight: 160
url: /it/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

Espande questa estensione in modo che includa l'argomento.

```csharp
public void Grow(Extent extent)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| estensione | Estensione | Altra estensione. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Il [`SpatialReferenceSystem`](../spatialreferencesystem/) di questo extent e dell'argomento non sono entrambi `null` e non sono uguali tra loro. |

## Osservazioni

Se il [`SpatialReferenceSystem`](../spatialreferencesystem/) di questo SRS è `null`, allora viene aggiornato con l'SRS dell'argomento.

### Vedi anche

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

Espande questa estensione in modo che includa il punto specificato.

```csharp
public void Grow(double x, double y)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| x | Double | Coordinata X da includere. |
| y | Double | Coordinata Y da includere. |

### Vedi anche

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


