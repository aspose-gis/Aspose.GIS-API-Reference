---
title: "VectorLayer.UseSpatialIndex"
second_title: "Aspose.GIS för .NET API-referens"
description: "VectorLayer-metod. Laddar spatialt index för att påskynda filtrering efter attributvärde i filtermetoder som WhereIntersects och NearestTo. Om indexet inte finns skapas det först. Använd forceRebuild för att tvinga ombyggnad av indexet."
type: docs
weight: 210
url: /sv/net/aspose.gis/vectorlayer/usespatialindex/
---
## UseSpatialIndex(string, bool) {#usespatialindex_1}

Laddar spatialt index för att påskynda filtrering efter attributvärde i filtermetoder som [`WhereIntersects`](../../featuressequence/whereintersects/) och [`NearestTo`](../nearestto/). Om indexet inte finns skapas det först. Använd *forceRebuild* för att tvinga ombyggnad av indexet.

```csharp
public void UseSpatialIndex(string indexPath, bool forceRebuild = false)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| indexPath | String | Sökväg till indexfilen. |
| forceRebuild | Boolean | Om indexet ska återskapas även om det redan finns. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| IOException | Ett I/O‑fel inträffade. |
| InvalidOperationException | Spatialt index är redan laddat för detta lager. |
| [GisException](../../gisexception/) | Filen finns och är inte en spatial indexfil skapad av Aspose.GIS. |

### Se även

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseSpatialIndex(AbstractPath, bool) {#usespatialindex}

Laddar spatialt index för att påskynda filtrering efter attributvärde i filtermetoder som [`WhereIntersects`](../../featuressequence/whereintersects/) och [`NearestTo`](../nearestto/). Om indexet inte finns skapas det först. Använd *forceRebuild* för att tvinga ombyggnad av indexet.

```csharp
public virtual void UseSpatialIndex(AbstractPath indexPath, bool forceRebuild = false)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| indexPath | AbstractPath | Sökväg till indexfilen. |
| forceRebuild | Boolean | Om indexet ska återskapas även om det redan finns. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| IOException | Ett I/O‑fel inträffade. |
| InvalidOperationException | Spatialt index är redan laddat för detta lager. |
| [GisException](../../gisexception/) | Filen finns och är inte en spatial indexfil skapad av Aspose.GIS. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


