---
title: "Dataset.EditLayerAt"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Dataset. Apre il layer con il nome specificato per la modifica"
type: docs
weight: 100
url: /it/net/aspose.gis/dataset/editlayerat/
---
## Dataset.EditLayerAt method

Apre il layer con il nome specificato per la modifica.

```csharp
public abstract VectorLayer EditLayerAt(int index, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| indice | Int32 | Indice del layer da modificare. |
| opzioni | DriverOptions | Opzioni di apertura. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale per nuove geometrie. |

### Valore di ritorno

Il layer aperto per la modifica.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | Il layer con il nome specificato non esiste; l'oggetto Options ha un tipo errato per questo dataset. |
| ArgumentException | L'oggetto Options ha un tipo errato per questo dataset. |
| ArgumentNullException | Il nome è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura della feature dal layer. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


