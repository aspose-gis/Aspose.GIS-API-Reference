---
title: "FeaturesSequence.WhereIntersects"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode FeaturesSequence. Filtre les entités en fonction de l'union de toutes les géométries dans une autre séquence d'entités"
type: docs
weight: 100
url: /fr/net/aspose.gis/featuressequence/whereintersects/
---
## WhereIntersects(FeaturesSequence) {#whereintersects_1}

Filtre les features en fonction de l'union de toutes les géométries dans une autre séquence de features.

```csharp
public FeaturesSequence WhereIntersects(FeaturesSequence sequence)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| séquence | FeaturesSequence | Autre séquence d'entités. |

### Valeur de retour

Entités qui intersectent l'union de toutes les géométries dans une autre séquence d'entités.

### Voir aussi

* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## WhereIntersects(IGeometry) {#whereintersects_2}

Filtre les features en fonction de la géométrie fournie.

```csharp
public virtual FeaturesSequence WhereIntersects(IGeometry geometry)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| géométrie | IGeometry | Filtrer la géométrie. |

### Valeur de retour

Entités qui intersectent la géométrie fournie.

### Voir aussi

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## WhereIntersects(Extent) {#whereintersects}

Filtre les features en fonction de l'étendue.

```csharp
public virtual FeaturesSequence WhereIntersects(Extent extent)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| étendue | Étendue | Filtrer l'étendue. |

### Valeur de retour

Entités qui intersectent la géométrie fournie.

### Voir aussi

* class [Extent](../../extent/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


