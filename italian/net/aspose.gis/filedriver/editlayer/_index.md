---
title: "FileDriver.EditLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo FileDriver. Apre un layer per la modifica."
type: docs
weight: 70
url: /it/net/aspose.gis/filedriver/editlayer/
---
## EditLayer(string, DriverOptions) {#editlayer_1}

Apre un layer per la modifica.

```csharp
public VectorLayer EditLayer(string path, DriverOptions options = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura della feature dal file. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, DriverOptions) {#editlayer}

Apre un layer per la modifica.

```csharp
public virtual VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura della feature dal file. |
| NotSupportedException | Il driver non può modificare i layer. |
| IOException | Si è verificato un errore di I/O. |

## Osservazioni

Il driver crea un layer interno con tutte le feature. Ma abbiamo la possibilità di utilizzare lo spazio su disco invece della RAM. Esistono driver per un uso più ottimale delle risorse (vedi la documentazione specifica del driver). Inoltre il driver può modificare un layer se può creare e aprire i layer.

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


