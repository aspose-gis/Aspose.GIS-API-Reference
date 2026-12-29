---
title: "VectorMapLayer.ImportSldFromString"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "VectorMapLayer-Methode. Importiert Stil aus dem angegebenen Styled Layer Descriptor-String."
type: docs
weight: 70
url: /de/net/aspose.gis.rendering/vectormaplayer/importsldfromstring/
---
## VectorMapLayer.ImportSldFromString method

Importiert den Stil aus dem angegebenen Styled-Layer-Descriptor-String.

```csharp
public void ImportSldFromString(string sld, SldImportOptions options = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sld | String | Styled Layer Descriptor. |
| Optionen | SldImportOptions | Importoptionen. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| XmlException | Beim Parsen des XML ist ein Fehler aufgetreten. |
| FormatException | Im XML wurde kein SLD-Stil gefunden. |

## Bemerkungen

Diese Methode überschreibt den Wert der [`Symbolizer`](../symbolizer/) Eigenschaft.

### Siehe auch

* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


