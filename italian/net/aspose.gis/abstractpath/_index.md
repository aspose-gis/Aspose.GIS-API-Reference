---
title: "Classe AbstractPath"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.AbstractPath. Un AbstractPath è una classe base per classi che specificano una posizione unica in un ambiente simile a un file system, come un file system locale, un archivio di file remoto o un archivio ZIP, tra gli altri."
type: docs
weight: 10
url: /it/net/aspose.gis/abstractpath/
---
## AbstractPath class

Un `AbstractPath` è una classe base per le classi che specificano una posizione univoca in un ambiente simile a un file system, come un file system locale, un archivio di file remoto o un archivio ZIP, tra gli altri.

```csharp
public abstract class AbstractPath
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| abstract [Location](../../aspose.gis/abstractpath/location/) { get; } | Ottiene una rappresentazione stringa della posizione di questo `AbstractPath`. |
| abstract [Separator](../../aspose.gis/abstractpath/separator/) { get; } | Ottiene un carattere separatore usato per separare i livelli di directory della stringa [`Location`](./location/). |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [FromLocalPath](../../aspose.gis/abstractpath/fromlocalpath/)(string) | Crea un `AbstractPath` che rappresenta una posizione sul file system locale. |
| static [FromStream](../../aspose.gis/abstractpath/fromstream/)(Stream) | Crea un `AbstractPath` da uno Stream. |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Combina questo `AbstractPath` con i componenti di percorso specificati. |
| abstract [Delete](../../aspose.gis/abstractpath/delete/)() | Elimina un file a cui punta questo percorso. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Restituisce l'estensione di questo `AbstractPath`. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Restituisce il nome file e l'estensione di questo `AbstractPath`. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Restituisce il nome file di questo `AbstractPath` senza l'estensione. |
| abstract [IsFile](../../aspose.gis/abstractpath/isfile/)() | Restituisce un valore che indica se questo percorso punta a un file esistente che può essere aperto per la lettura. |
| abstract [ListDirectory](../../aspose.gis/abstractpath/listdirectory/)() | Restituisce i percorsi situati all'interno di questo `AbstractPath`, se è una directory. |
| abstract [Open](../../aspose.gis/abstractpath/open/)(FileAccess) | Apre questo `AbstractPath` come file. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Restituisce un nuovo `AbstractPath` con l'estensione del file modificata al valore specificato. |

## Osservazioni

Un `AbstractPath` può specificare una posizione su un file system locale, una posizione su un file system remoto o un archivio esterno come Azure Blob storage, e così via. La posizione può puntare a oggetti simili a file esistenti o non esistenti, oggetti simili a directory, o avere qualsiasi altro significato ragionevole per l'ambiente a cui appartiene. Per esempio, un erede di `AbstractPath` che rappresenta una posizione su un file system locale può puntare a un file esistente, a una directory, o a un luogo nel file system che non è stato ancora creato. Per rendere disponibile un nuovo archivio simile a un file system a `Aspose.GIS`, è necessario ereditare questa classe e implementare i suoi metodi astratti.

### Vedi anche

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


