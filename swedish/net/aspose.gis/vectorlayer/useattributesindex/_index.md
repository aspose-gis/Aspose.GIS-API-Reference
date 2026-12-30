---
title: "VectorLayer.UseAttributesIndex"
second_title: "Aspose.GIS för .NET API-referens"
description: "VectorLayer‑metod. Laddar ett attributindex för att snabba upp filtrering efter attributvärden i filtermetoder som WhereGreater. Om indexet inte finns skapas det först. Använd forceRebuild för att tvinga indexåterskapning."
type: docs
weight: 200
url: /sv/net/aspose.gis/vectorlayer/useattributesindex/
---
## UseAttributesIndex(string, string, bool) {#useattributesindex_1}

Laddar ett attributindex för att snabba upp filtrering efter attributvärden i filtermetoder som [`WhereGreater`](../../featuressequence/wheregreater/). Om indexet inte finns skapas det först. Använd *forceRebuild* för att tvinga indexåterskapning.

```csharp
public void UseAttributesIndex(string indexPath, string attributeName, bool forceRebuild = false)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| indexPath | String | Sökväg till indexfilen. |
| attributeName | String | Namn på attributet som indexet ska byggas på. |
| forceRebuild | Boolean | Om indexet ska återskapas även om det redan finns. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | Attributet med det namnet finns inte i lagret. |
| IOException | Ett I/O‑fel inträffade. |
| InvalidOperationException | Index för det angivna attributet är redan laddat för detta lager. |
| [GisException](../../gisexception/) | Filen finns och den är inte en attributindexfil skapad av Aspose.GIS. |

### Se även

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseAttributesIndex(AbstractPath, string, bool) {#useattributesindex}

Laddar ett attributindex för att snabba upp filtrering efter attributvärden i filtermetoder som [`WhereGreater`](../../featuressequence/wheregreater/). Om indexet inte finns skapas det först. Använd *forceRebuild* för att tvinga indexåterskapning.

```csharp
public virtual void UseAttributesIndex(AbstractPath indexPath, string attributeName, 
    bool forceRebuild = false)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| indexPath | AbstractPath | Sökväg till indexfilen. |
| attributeName | String | Namn på attributet som indexet ska byggas på. |
| forceRebuild | Boolean | Om indexet ska återskapas även om det redan finns. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | Attributet med det namnet finns inte i lagret. |
| IOException | Ett I/O‑fel inträffade. |
| InvalidOperationException | Index för det angivna attributet är redan laddat för detta lager. |
| [GisException](../../gisexception/) | Filen finns och den är inte en attributindexfil skapad av Aspose.GIS. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


