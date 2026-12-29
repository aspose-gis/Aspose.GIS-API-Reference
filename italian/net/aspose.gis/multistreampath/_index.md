---
title: "Classe MultiStreamPath"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.MultiStreamPath. Questa classe lavora con formati che contengono diversi file"
type: docs
weight: 3430
url: /it/net/aspose.gis/multistreampath/
---
## MultiStreamPath class

Questa classe lavora con formati che contengono più file.

```csharp
public class MultiStreamPath : AbstractPath, IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [MultiStreamPath](multistreampath/)(string, Dictionary&lt;string, Stream&gt;) | Crea un'istanza di `MultiStreamPath`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| override [Location](../../aspose.gis/multistreampath/location/) { get; } | Ottiene una rappresentazione stringa della posizione di questo `AbstractPath`. |
| override [Separator](../../aspose.gis/multistreampath/separator/) { get; } | Ottiene un carattere separatore usato per separare i livelli di directory della stringa [`Location`](./location/). |
| [StreamSet](../../aspose.gis/multistreampath/streamset/) { get; } | Un insieme di stream effettivi che sono mappati ai nomi file. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Combina questo [`AbstractPath`](../abstractpath/) con i componenti di percorso specificati. |
| override [Delete](../../aspose.gis/multistreampath/delete/)() | Elimina un file a cui punta questo percorso. |
| [Dispose](../../aspose.gis/multistreampath/dispose/)() | Distrugge l'oggetto e i suoi contenuti. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Restituisce l'estensione di questo [`AbstractPath`](../abstractpath/). |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Restituisce il nome file e l'estensione di questo [`AbstractPath`](../abstractpath/). |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Restituisce il nome file di questo [`AbstractPath`](../abstractpath/) senza l'estensione. |
| override [IsFile](../../aspose.gis/multistreampath/isfile/)() | Restituisce un valore che indica se questo percorso punta a un file esistente che può essere aperto per la lettura. |
| override [ListDirectory](../../aspose.gis/multistreampath/listdirectory/)() | Restituisce i percorsi situati all'interno di questo `AbstractPath`, se è una directory. |
| override [Open](../../aspose.gis/multistreampath/open/)(FileAccess) | Astrazione di un insieme di formati multi-file di streaming aperti per l'accesso ai dati. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Restituisce un nuovo [`AbstractPath`](../abstractpath/) con l'estensione del file modificata al valore specificato. |

### Vedi anche

* class [AbstractPath](../abstractpath/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


