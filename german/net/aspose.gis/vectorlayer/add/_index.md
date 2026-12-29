---
title: "VectorLayer.Add"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "VectorLayer-Methode. Fügt dem Layer ein neues Feature hinzu, sofern es vom Driver des VectorLayers unterstützt wird."
type: docs
weight: 80
url: /de/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

Fügt dem Layer ein neues Feature hinzu, falls es vom [`VectorLayer`](../)'s [`Driver`](../driver/) unterstützt wird.

```csharp
public virtual void Add(Feature feature)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Feature | Feature | Das hinzuzufügende Feature. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Wird ausgelöst, wenn der Layer schreibgeschützt ist. |

### Siehe auch

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

Fügt dem Layer ein neues Feature mit dem angegebenen Stil hinzu, falls es vom [`VectorLayer`](../)'s [`Driver`](../driver/) unterstützt wird.

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Feature | Feature | Das hinzuzufügende Feature. |
| Stil | IFeatureStyle | Der Feature-Stil. Verwenden Sie `null`, um einen fehlenden Stil anzuzeigen. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Wird ausgelöst, wenn der Layer keine Stile unterstützt oder schreibgeschützt ist. |
| InvalidOperationException | Wird ausgelöst, wenn die editierbaren Layer keine Stile unterstützen. |
| ArgumentException | Wird ausgelöst, wenn der Stil nicht zum Treibertyp passt. |

### Siehe auch

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


