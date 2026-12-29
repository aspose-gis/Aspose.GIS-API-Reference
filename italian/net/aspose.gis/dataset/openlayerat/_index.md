---
title: "Dataset.OpenLayerAt"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Dataset. Apre il layer all'indice specificato per la lettura"
type: docs
weight: 140
url: /it/net/aspose.gis/dataset/openlayerat/
---
## Dataset.OpenLayerAt method

Apre il layer all'indice specificato per la lettura.

```csharp
public abstract VectorLayer OpenLayerAt(int index, DriverOptions options = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| indice | Int32 | Indice del layer da aprire. |
| opzioni | DriverOptions | Opzioni di apertura. |

### Valore di ritorno

Il layer aperto per la lettura.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo errato per questo dataset. |
| ArgumentOutOfRangeException | L'indice è fuori dall'intervallo |
| ArgumentException | L'oggetto Options ha un tipo errato per questo dataset. |
| [GisException](../../gisexception/) | Errore nella lettura della feature dal layer. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


