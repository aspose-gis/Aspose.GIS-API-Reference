---
title: "FeaturesSequence.WhereIntersects"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "FeaturesSequence metodo. Filtra le feature in base all'unione di tutte le geometrie nella altra sequenza di feature."
type: docs
weight: 100
url: /it/net/aspose.gis/featuressequence/whereintersects/
---
## WhereIntersects(FeaturesSequence) {#whereintersects_1}

Filtra le feature in base all'unione di tutte le geometrie in un'altra sequenza di feature.

```csharp
public FeaturesSequence WhereIntersects(FeaturesSequence sequence)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sequenza | FeaturesSequence | Altra sequenza di feature. |

### Valore di ritorno

Feature che si intersecano con l'unione di tutte le geometrie nella altra sequenza di feature.

### Vedi anche

* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## WhereIntersects(IGeometry) {#whereintersects_2}

Filtra le feature in base alla geometria fornita.

```csharp
public virtual FeaturesSequence WhereIntersects(IGeometry geometry)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| geometria | IGeometry | Geometria di filtro. |

### Valore di ritorno

Features che intersecano la geometria fornita.

### Vedi anche

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## WhereIntersects(Extent) {#whereintersects}

Filtra le feature in base all'estensione.

```csharp
public virtual FeaturesSequence WhereIntersects(Extent extent)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| estensione | Estensione | Estensione del filtro. |

### Valore di ritorno

Features che intersecano la geometria fornita.

### Vedi anche

* class [Extent](../../extent/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


