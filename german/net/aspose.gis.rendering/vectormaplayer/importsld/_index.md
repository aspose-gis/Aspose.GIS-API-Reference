---
title: "VectorMapLayer.ImportSld"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "VectorMapLayer-Methode. Importiert Stil aus einer Styled Layer Descriptor-Datei, die sich am angegebenen Pfad befindet."
type: docs
weight: 60
url: /de/net/aspose.gis.rendering/vectormaplayer/importsld/
---
## ImportSld(string, SldImportOptions) {#importsld_1}

Importiert den Stil aus einer Styled-Layer-Descriptor-Datei, die sich am angegebenen Pfad befindet.

```csharp
public void ImportSld(string path, SldImportOptions options = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Styled Layer Descriptor-Datei. |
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

---

## ImportSld(AbstractPath, SldImportOptions) {#importsld}

Importiert den Stil aus einer Styled-Layer-Descriptor-Datei, die sich am angegebenen Pfad befindet.

```csharp
public void ImportSld(AbstractPath path, SldImportOptions options = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Styled Layer Descriptor-Datei. |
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

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


