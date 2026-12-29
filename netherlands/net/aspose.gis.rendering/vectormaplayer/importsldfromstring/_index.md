---
title: "VectorMapLayer.ImportSldFromString"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "VectorMapLayer-methode. Importeert stijl vanuit de opgegeven Styled Layer Descriptor-tekenreeks"
type: docs
weight: 70
url: /nl/net/aspose.gis.rendering/vectormaplayer/importsldfromstring/
---
## VectorMapLayer.ImportSldFromString method

Importeert stijl vanuit de opgegeven Styled Layer Descriptor-tekenreeks.

```csharp
public void ImportSldFromString(string sld, SldImportOptions options = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sld | String | Styled Layer Descriptor. |
| opties | SldImportOptions | Importopties. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| XmlException | Er is een fout opgetreden tijdens het parseren van de XML. |
| FormatException | Er is geen SLD-stijl gevonden in de XML. |

## Opmerkingen

Deze methode overschrijft de waarde van de [`Symbolizer`](../symbolizer/) eigenschap.

### Zie ook

* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


