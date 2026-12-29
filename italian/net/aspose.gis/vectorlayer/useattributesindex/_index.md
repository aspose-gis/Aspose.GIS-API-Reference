---
title: "VectorLayer.UseAttributesIndex"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo VectorLayer. Carica l'indice degli attributi per velocizzare il filtraggio per valore degli attributi nei metodi di filtro come WhereGreater. Se l'indice non esiste lo crea prima. Usa forceRebuild per forzare la ricreazione dell'indice."
type: docs
weight: 200
url: /it/net/aspose.gis/vectorlayer/useattributesindex/
---
## UseAttributesIndex(string, string, bool) {#useattributesindex_1}

Carica l'indice degli attributi per velocizzare il filtraggio per valore degli attributi nei metodi di filtro come [`WhereGreater`](../../featuressequence/wheregreater/). Se l'indice non esiste lo crea prima. Usa *forceRebuild* per forzare la ricreazione dell'indice.

```csharp
public void UseAttributesIndex(string indexPath, string attributeName, bool forceRebuild = false)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| indexPath | String | Percorso del file indice. |
| attributeName | String | Nome dell'attributo su cui creare l'indice. |
| forceRebuild | Boolean | Indica se ricreare l'indice anche se esiste già. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | L'attributo con questo nome non esiste nel layer. |
| IOException | Si è verificato un errore di I/O. |
| InvalidOperationException | L'indice per l'attributo specificato è già caricato per questo layer. |
| [GisException](../../gisexception/) | Il file esiste e non è un file indice di attributi creato da Aspose.GIS. |

### Vedi anche

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseAttributesIndex(AbstractPath, string, bool) {#useattributesindex}

Carica l'indice degli attributi per velocizzare il filtraggio per valore degli attributi nei metodi di filtro come [`WhereGreater`](../../featuressequence/wheregreater/). Se l'indice non esiste lo crea prima. Usa *forceRebuild* per forzare la ricreazione dell'indice.

```csharp
public virtual void UseAttributesIndex(AbstractPath indexPath, string attributeName, 
    bool forceRebuild = false)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| indexPath | AbstractPath | Percorso del file indice. |
| attributeName | String | Nome dell'attributo su cui creare l'indice. |
| forceRebuild | Boolean | Indica se ricreare l'indice anche se esiste già. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | L'attributo con questo nome non esiste nel layer. |
| IOException | Si è verificato un errore di I/O. |
| InvalidOperationException | L'indice per l'attributo specificato è già caricato per questo layer. |
| [GisException](../../gisexception/) | Il file esiste e non è un file indice di attributi creato da Aspose.GIS. |

### Vedi anche

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


