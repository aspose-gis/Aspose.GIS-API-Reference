---
title: "VectorLayer.Add"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo VectorLayer. Aggiunge una nuova feature al layer se supportato dal driver VectorLayers."
type: docs
weight: 80
url: /it/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

Aggiunge una nuova feature al layer, se supportato dal [`VectorLayer`](../) del suo [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| feature | Feature | La feature da aggiungere. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | viene lanciata se il layer è in sola lettura. |

### Vedi anche

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

Aggiunge una nuova feature con lo stile specificato al layer, se supportato dal [`VectorLayer`](../) del suo [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| feature | Feature | La feature da aggiungere. |
| style | IFeatureStyle | Lo stile della feature. Usa `null` per indicare lo stile mancante. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | viene lanciata se il layer non supporta gli stili o se è in sola lettura. |
| InvalidOperationException | viene lanciata se i layer modificabili non supportano gli stili. |
| ArgumentException | viene lanciata se lo stile non corrisponde al tipo di driver. |

### Vedi anche

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


