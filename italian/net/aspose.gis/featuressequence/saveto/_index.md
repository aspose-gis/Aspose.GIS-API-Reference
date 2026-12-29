---
title: "FeaturesSequence.SaveTo"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo FeaturesSequence. Salva la sequenza di feature nel layer"
type: docs
weight: 50
url: /it/net/aspose.gis/featuressequence/saveto/
---
## SaveTo(string, FileDriver) {#saveto_2}

Salva la sequenza di feature nel layer.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| destinationPath | String | Percorso del layer di output. |
| destinationDriver | FileDriver | Il driver di formato per il layer di output. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Qualsiasi argomento è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura o scrittura della feature da/al file. |
| IOException | Si è verificato un errore di I/O. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La trasformazione della geometria delle feature dal sistema di riferimento spaziale di origine a quello di destinazione è fallita. |

### Vedi anche

* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver) {#saveto}

Salva la sequenza di feature nel layer.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| destinationPath | AbstractPath | Percorso del layer di output. |
| destinationDriver | FileDriver | Il driver di formato per il layer di output. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| [GisException](../../gisexception/) | Errore nella lettura o scrittura della feature da/al file. |
| IOException | Si è verificato un errore di I/O. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La trasformazione della geometria delle feature dal sistema di riferimento spaziale di origine a quello di destinazione è fallita. |

### Vedi anche

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(string, FileDriver, SavingOptions) {#saveto_3}

Salva la sequenza di feature nel layer.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver, SavingOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| destinationPath | String | Percorso del layer di output. |
| destinationDriver | FileDriver | Il driver di formato per il layer di output. |
| opzioni | SavingOptions | Opzioni per la procedura di salvataggio. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| [GisException](../../gisexception/) | Errore nella lettura o scrittura della feature da/al file. |
| IOException | Si è verificato un errore di I/O. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La trasformazione della geometria delle feature dal sistema di riferimento spaziale di origine a quello di destinazione è fallita. |
| NotSupportedException | Il sistema di riferimento spaziale specificato in *options* non è supportato da *destinationDriver*. |

### Vedi anche

* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver, SavingOptions) {#saveto_1}

Salva la sequenza di feature nel layer.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver, 
    SavingOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| destinationPath | AbstractPath | Percorso del layer di output. |
| destinationDriver | FileDriver | Il driver di formato per il layer di output. |
| opzioni | SavingOptions | Opzioni per la procedura di salvataggio. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| [GisException](../../gisexception/) | Errore nella lettura o scrittura della feature da/al file. |
| IOException | Si è verificato un errore di I/O. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La trasformazione della geometria delle feature dal sistema di riferimento spaziale di origine a quello di destinazione è fallita. |
| NotSupportedException | Il sistema di riferimento spaziale specificato in *options* non è supportato da *destinationDriver*. |

### Vedi anche

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


