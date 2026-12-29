---
title: "VectorMapLayer.ImportSld"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo VectorMapLayer. Importa lo stile dal file Styled Layer Descriptor situato al percorso specificato."
type: docs
weight: 60
url: /it/net/aspose.gis.rendering/vectormaplayer/importsld/
---
## ImportSld(string, SldImportOptions) {#importsld_1}

Importa lo stile da un file Styled Layer Descriptor situato al percorso specificato.

```csharp
public void ImportSld(string path, SldImportOptions options = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso al file Styled Layer Descriptor. |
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

---

## ImportSld(AbstractPath, SldImportOptions) {#importsld}

Importa lo stile da un file Styled Layer Descriptor situato al percorso specificato.

```csharp
public void ImportSld(AbstractPath path, SldImportOptions options = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso al file Styled Layer Descriptor. |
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

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


