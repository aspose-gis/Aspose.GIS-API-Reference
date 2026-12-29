---
title: "VectorLayer.UseSpatialIndex"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "VectorLayer metodo. Carica l'indice spaziale per velocizzare il filtraggio per valore degli attributi nei metodi di filtro come WhereIntersects e NearestTo. Se l'indice non esiste lo crea prima. Usa forceRebuild per forzare la ricreazione dell'indice."
type: docs
weight: 210
url: /it/net/aspose.gis/vectorlayer/usespatialindex/
---
## UseSpatialIndex(string, bool) {#usespatialindex_1}

Carica l'indice spaziale per velocizzare il filtraggio per valore degli attributi nei metodi di filtro come [`WhereIntersects`](../../featuressequence/whereintersects/) e [`NearestTo`](../nearestto/). Se l'indice non esiste lo crea prima. Usa *forceRebuild* per forzare la ricreazione dell'indice.

```csharp
public void UseSpatialIndex(string indexPath, bool forceRebuild = false)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| indexPath | String | Percorso del file indice. |
| forceRebuild | Boolean | Indica se ricreare l'indice anche se esiste già. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| IOException | Si è verificato un errore di I/O. |
| InvalidOperationException | L'indice spaziale è già caricato per questo livello. |
| [GisException](../../gisexception/) | Il file esiste e non è un file di indice spaziale creato da Aspose.GIS. |

### Vedi anche

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseSpatialIndex(AbstractPath, bool) {#usespatialindex}

Carica l'indice spaziale per velocizzare il filtraggio per valore degli attributi nei metodi di filtro come [`WhereIntersects`](../../featuressequence/whereintersects/) e [`NearestTo`](../nearestto/). Se l'indice non esiste lo crea prima. Usa *forceRebuild* per forzare la ricreazione dell'indice.

```csharp
public virtual void UseSpatialIndex(AbstractPath indexPath, bool forceRebuild = false)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| indexPath | AbstractPath | Percorso del file indice. |
| forceRebuild | Boolean | Indica se ricreare l'indice anche se esiste già. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| IOException | Si è verificato un errore di I/O. |
| InvalidOperationException | L'indice spaziale è già caricato per questo livello. |
| [GisException](../../gisexception/) | Il file esiste e non è un file di indice spaziale creato da Aspose.GIS. |

### Vedi anche

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


