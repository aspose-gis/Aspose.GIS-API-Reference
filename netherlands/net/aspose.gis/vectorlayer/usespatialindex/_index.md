---
title: "VectorLayer.UseSpatialIndex"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "VectorLayer methode. Laadt de ruimtelijke index om het filteren op attribuutwaarden in filtermethoden zoals WhereIntersects en NearestTo te versnellen. Als de index niet bestaat, wordt deze eerst aangemaakt. Gebruik forceRebuild om de index opnieuw te maken."
type: docs
weight: 210
url: /nl/net/aspose.gis/vectorlayer/usespatialindex/
---
## UseSpatialIndex(string, bool) {#usespatialindex_1}

Laadt de ruimtelijke index om het filteren op attribuutwaarden in filtermethoden zoals [`WhereIntersects`](../../featuressequence/whereintersects/) en [`NearestTo`](../nearestto/) te versnellen. Als de index niet bestaat, wordt deze eerst aangemaakt. Gebruik *forceRebuild* om de index opnieuw te maken.

```csharp
public void UseSpatialIndex(string indexPath, bool forceRebuild = false)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| indexPath | String | Pad naar het indexbestand. |
| forceRebuild | Boolean | Of de index opnieuw moet worden aangemaakt, zelfs als deze al bestaat. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Pad is `null`. |
| IOException | Er is een I/O-fout opgetreden. |
| InvalidOperationException | Ruimtelijke index is al geladen voor deze laag. |
| [GisException](../../gisexception/) | Bestand bestaat en het is geen ruimtelijke indexbestand gemaakt door Aspose.GIS. |

### Zie ook

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseSpatialIndex(AbstractPath, bool) {#usespatialindex}

Laadt de ruimtelijke index om het filteren op attribuutwaarden in filtermethoden zoals [`WhereIntersects`](../../featuressequence/whereintersects/) en [`NearestTo`](../nearestto/) te versnellen. Als de index niet bestaat, wordt deze eerst aangemaakt. Gebruik *forceRebuild* om de index opnieuw te maken.

```csharp
public virtual void UseSpatialIndex(AbstractPath indexPath, bool forceRebuild = false)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| indexPath | AbstractPath | Pad naar het indexbestand. |
| forceRebuild | Boolean | Of de index opnieuw moet worden aangemaakt, zelfs als deze al bestaat. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Pad is `null`. |
| IOException | Er is een I/O-fout opgetreden. |
| InvalidOperationException | Ruimtelijke index is al geladen voor deze laag. |
| [GisException](../../gisexception/) | Bestand bestaat en het is geen ruimtelijke indexbestand gemaakt door Aspose.GIS. |

### Zie ook

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


