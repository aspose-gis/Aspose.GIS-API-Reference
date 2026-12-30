---
title: "VectorLayer.Add"
second_title: "Aspose.GIS for .NET API Referansı"
description: "VectorLayer yöntemi. VectorLayers Driver destekliyorsa katmana yeni bir özellik ekler."
type: docs
weight: 80
url: /tr/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

Katmana yeni bir özellik ekler, eğer [`VectorLayer`](../)'ın [`Driver`](../driver/) tarafından destekleniyorsa.

```csharp
public virtual void Add(Feature feature)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| feature | Feature | Eklenecek özellik. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Katman yalnızca okunabilir olduğunda fırlatılır. |

### Ayrıca Bakınız

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

Belirtilen stil ile yeni bir özelliği katmana ekler, eğer [`VectorLayer`](../)'ın [`Driver`](../driver/) tarafından destekleniyorsa.

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| feature | Feature | Eklenecek özellik. |
| style | IFeatureStyle | Özellik stili. Eksik stil için `null` kullanın. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Katman stilleri desteklemiyorsa veya katman yalnızca okunabilir ise fırlatılır. |
| InvalidOperationException | Düzenlenebilir katman stilleri desteklemiyorsa fırlatılır. |
| ArgumentException | Stil sürücü türüyle eşleşmiyorsa fırlatılır. |

### Ayrıca Bakınız

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


