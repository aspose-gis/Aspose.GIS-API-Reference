---
title: "VectorLayer.Add"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode VectorLayer. Ajoute une nouvelle entité à la couche si le pilote du VectorLayers le prend en charge."
type: docs
weight: 80
url: /fr/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

Ajoute une nouvelle entité à la couche, si le [`VectorLayer`](../) et son [`Driver`](../driver/) le prennent en charge.

```csharp
public virtual void Add(Feature feature)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| feature | Feature | L'entité à ajouter. |

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | est levée si la couche est en lecture seule. |

### Voir aussi

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

Ajoute une nouvelle entité avec le style spécifié à la couche, si le [`VectorLayer`](../) et son [`Driver`](../driver/) le prennent en charge.

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| feature | Feature | L'entité à ajouter. |
| style | IFeatureStyle | Le style de l'entité. Utilisez `null` pour indiquer l'absence de style. |

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | est levée si la couche ne prend pas en charge les styles ou si elle est en lecture seule. |
| InvalidOperationException | est levée si les couches modifiables ne prennent pas en charge les styles. |
| ArgumentException | est levée si le style ne correspond pas au type de pilote. |

### Voir aussi

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


