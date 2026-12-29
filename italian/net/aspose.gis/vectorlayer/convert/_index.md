---
title: "VectorLayer.Convert"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo VectorLayer. Converte un layer in un formato diverso."
type: docs
weight: 220
url: /it/net/aspose.gis/vectorlayer/convert/
---
## Convert(string, FileDriver, string, FileDriver) {#convert_2}

Converti un layer in un formato diverso.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sourcePath | String | Percorso del layer che sarà convertito. |
| sourceDriver | FileDriver | Il driver di formato per il layer di origine. |
| destinationPath | String | Percorso del layer che sarà creato come risultato della conversione. |
| destinationDriver | FileDriver | Il driver di formato per il layer di destinazione. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Uno dei percorsi è `null`. |

### Vedi anche

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver) {#convert}

Converti un layer in un formato diverso.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sourcePath | AbstractPath | Percorso del layer che sarà convertito. |
| sourceDriver | FileDriver | Il driver di formato per il layer di origine. |
| destinationPath | AbstractPath | Percorso del layer che sarà creato come risultato della conversione. |
| destinationDriver | FileDriver | Il driver di formato per il layer di destinazione. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Uno dei percorsi è `null`. |

### Vedi anche

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(string, FileDriver, string, FileDriver, ConversionOptions) {#convert_3}

Converti un layer in un formato diverso.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver, ConversionOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sourcePath | String | Percorso del layer che sarà convertito. |
| sourceDriver | FileDriver | Il driver di formato per il layer di origine. |
| destinationPath | String | Percorso del layer che sarà creato come risultato della conversione. |
| destinationDriver | FileDriver | Il driver di formato per il layer di destinazione. |
| opzioni | ConversionOptions | Opzioni per la procedura di conversione. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Uno dei percorsi è `null`. |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| [GisException](../../gisexception/) | Errore nella lettura o scrittura della feature da/al file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il sistema di riferimento spaziale specificato in *options* non è supportato da *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La trasformazione della geometria delle feature dal sistema di riferimento spaziale di origine a quello di destinazione è fallita. |

### Vedi anche

* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) {#convert_1}

Converti un layer in un formato diverso.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver, ConversionOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sourcePath | AbstractPath | Percorso del layer che sarà convertito. |
| sourceDriver | FileDriver | Il driver di formato per il layer di origine. |
| destinationPath | AbstractPath | Percorso del layer che sarà creato come risultato della conversione. |
| destinationDriver | FileDriver | Il driver di formato per il layer di destinazione. |
| opzioni | ConversionOptions | Opzioni per la procedura di conversione. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Uno dei percorsi è `null`. |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| [GisException](../../gisexception/) | Errore nella lettura o scrittura della feature da/al file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il sistema di riferimento spaziale specificato in *options* non è supportato da *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La trasformazione della geometria delle feature dal sistema di riferimento spaziale di origine a quello di destinazione è fallita. |

### Vedi anche

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


