---
title: "Feature.CopyValues"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Feature. Copia i valori degli attributi da un'altra feature"
type: docs
weight: 20
url: /it/net/aspose.gis/feature/copyvalues/
---
## Feature.CopyValues method

Copia i valori degli attributi da un'altra caratteristica.

```csharp
public void CopyValues(Feature inputFeature)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| inputFeature | Feature | La feature da cui copiare i valori. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | L'attributo con questo nome non esiste in questo livello. |
| InvalidOperationException | L'attributo non è bloccato. |
| InvalidOperationException | Il valore di input è null e l'attributo in questa feature non può essere null. |
| [GisException](../../gisexception/) | Un attributo ha lo stesso nome ma tipi di dati diversi nelle feature. |

## Osservazioni

Questo metodo copia solo gli attributi con nomi corrispondenti.

### Vedi anche

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


