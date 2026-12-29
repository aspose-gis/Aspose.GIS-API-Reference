---
title: "VectorLayer.Add"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "VectorLayer-methode. Voegt een nieuw feature toe aan de laag als dit wordt ondersteund door de VectorLayers-driver."
type: docs
weight: 80
url: /nl/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

Voegt een nieuw feature toe aan de laag, als dit wordt ondersteund door de [`VectorLayer`](../)'s [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| feature | Feature | Het toe te voegen feature. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | wordt gegooid als de laag alleen-lezen is. |

### Zie ook

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

Voegt een nieuw feature met de opgegeven stijl toe aan de laag, als dit wordt ondersteund door de [`VectorLayer`](../)'s [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| feature | Feature | Het toe te voegen feature. |
| style | IFeatureStyle | De feature-stijl. Gebruik `null` om een ontbrekende stijl aan te geven. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | wordt gegooid als de laag geen stijlen ondersteunt of als de laag alleen-lezen is. |
| InvalidOperationException | wordt gegooid als de bewerkbare lagen geen stijlen ondersteunen. |
| ArgumentException | wordt gegooid als de stijl niet overeenkomt met het type driver. |

### Zie ook

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


