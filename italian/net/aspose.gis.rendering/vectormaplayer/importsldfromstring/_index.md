---
title: "VectorMapLayer.ImportSldFromString"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo VectorMapLayer. Importa lo stile dalla stringa Styled Layer Descriptor specificata."
type: docs
weight: 70
url: /it/net/aspose.gis.rendering/vectormaplayer/importsldfromstring/
---
## VectorMapLayer.ImportSldFromString method

Importa lo stile dalla stringa Styled Layer Descriptor specificata.

```csharp
public void ImportSldFromString(string sld, SldImportOptions options = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sld | String | Styled Layer Descriptor. |
| opzioni | SldImportOptions | Opzioni di importazione. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| XmlException | Si è verificato un errore durante l'analisi dell'XML. |
| FormatException | Nessuno stile SLD è stato trovato nell'XML. |

## Osservazioni

Questo metodo sovrascrive il valore della proprietà [`Symbolizer`](../symbolizer/).

### Vedi anche

* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


