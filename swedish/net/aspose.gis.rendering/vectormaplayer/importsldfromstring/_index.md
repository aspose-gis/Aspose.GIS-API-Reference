---
title: "VectorMapLayer.ImportSldFromString"
second_title: "Aspose.GIS för .NET API-referens"
description: "VectorMapLayer‑metod. Importerar stil från den angivna Styled Layer Descriptor‑strängen"
type: docs
weight: 70
url: /sv/net/aspose.gis.rendering/vectormaplayer/importsldfromstring/
---
## VectorMapLayer.ImportSldFromString method

Importerar stil från den angivna Styled Layer Descriptor‑strängen.

```csharp
public void ImportSldFromString(string sld, SldImportOptions options = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sld | String | Stiliserad lagerbeskrivning. |
| alternativ | SldImportOptions | Importalternativ. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| XmlException | Ett fel inträffade när XML‑filen skulle parsas. |
| FormatException | Ingen SLD‑stil hittades i XML‑filen. |

## Anmärkningar

Denna metod skriver över värdet för [`Symbolizer`](../symbolizer/)‑egenskapen.

### Se även

* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


