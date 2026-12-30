---
title: "VectorMapLayer.ImportSld"
second_title: "Aspose.GIS för .NET API-referens"
description: "VectorMapLayer‑metod. Importerar stil från Styled Layer Descriptor‑filen som finns på den angivna sökvägen"
type: docs
weight: 60
url: /sv/net/aspose.gis.rendering/vectormaplayer/importsld/
---
## ImportSld(string, SldImportOptions) {#importsld_1}

Importerar stil från Styled Layer Descriptor‑fil som finns på den angivna sökvägen.

```csharp
public void ImportSld(string path, SldImportOptions options = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till Styled Layer Descriptor‑filen. |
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

---

## ImportSld(AbstractPath, SldImportOptions) {#importsld}

Importerar stil från Styled Layer Descriptor‑fil som finns på den angivna sökvägen.

```csharp
public void ImportSld(AbstractPath path, SldImportOptions options = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till Styled Layer Descriptor‑filen. |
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

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


