---
title: "VectorLayer.UseAttributesIndex"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "VectorLayer methode. Laadt attributenindex om het filteren op attributenwaarde in filtermethoden zoals WhereGreater te versnellen. Als de index niet bestaat, wordt deze eerst aangemaakt. Gebruik forceRebuild om de index opnieuw te bouwen."
type: docs
weight: 200
url: /nl/net/aspose.gis/vectorlayer/useattributesindex/
---
## UseAttributesIndex(string, string, bool) {#useattributesindex_1}

Laadt attribuutindex om het filteren op attribuutwaarden te versnellen in filtermethoden zoals [`WhereGreater`](../../featuressequence/wheregreater/). Als de index niet bestaat, wordt deze eerst aangemaakt. Gebruik *forceRebuild* om het index opnieuw te bouwen.

```csharp
public void UseAttributesIndex(string indexPath, string attributeName, bool forceRebuild = false)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| indexPath | String | Pad naar het indexbestand. |
| attributeName | String | Naam van het attribuut waarop de index moet worden gebouwd. |
| forceRebuild | Boolean | Of de index opnieuw moet worden aangemaakt, zelfs als deze al bestaat. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | Attribuut met die naam bestaat niet in de laag. |
| IOException | Er is een I/O-fout opgetreden. |
| InvalidOperationException | Index voor het opgegeven attribuut is al geladen voor deze laag. |
| [GisException](../../gisexception/) | Bestand bestaat en is geen attribuutindexbestand gemaakt door Aspose.GIS. |

### Zie ook

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseAttributesIndex(AbstractPath, string, bool) {#useattributesindex}

Laadt attribuutindex om het filteren op attribuutwaarden te versnellen in filtermethoden zoals [`WhereGreater`](../../featuressequence/wheregreater/). Als de index niet bestaat, wordt deze eerst aangemaakt. Gebruik *forceRebuild* om het index opnieuw te bouwen.

```csharp
public virtual void UseAttributesIndex(AbstractPath indexPath, string attributeName, 
    bool forceRebuild = false)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| indexPath | AbstractPath | Pad naar het indexbestand. |
| attributeName | String | Naam van het attribuut waarop de index moet worden gebouwd. |
| forceRebuild | Boolean | Of de index opnieuw moet worden aangemaakt, zelfs als deze al bestaat. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | Attribuut met die naam bestaat niet in de laag. |
| IOException | Er is een I/O-fout opgetreden. |
| InvalidOperationException | Index voor het opgegeven attribuut is al geladen voor deze laag. |
| [GisException](../../gisexception/) | Bestand bestaat en is geen attribuutindexbestand gemaakt door Aspose.GIS. |

### Zie ook

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


