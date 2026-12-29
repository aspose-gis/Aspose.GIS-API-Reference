---
title: "GeoConvert.TryParsePointText"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo GeoConvert. Converte la stringa che contiene coordinate in un oggetto IPoint. Un valore di ritorno indica se la conversione è riuscita o meno."
type: docs
weight: 30
url: /it/net/aspose.gis/geoconvert/tryparsepointtext/
---
## GeoConvert.TryParsePointText method

Converte la stringa che contiene coordinate in un oggetto IPoint. Il valore restituito indica se la conversione è riuscita o meno.

```csharp
public static bool TryParsePointText(string text, out IPoint point)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| testo | String | Una stringa che contiene coordinate da convertire. La stringa deve contenere sia la latitudine che la longitudine. Le coordinate devono essere separate da spazi, da virgola o da punto e virgola. |
| punto | IPoint& | Quando questo metodo restituisce, contiene l'oggetto IPoint con le coordinate analizzate, se la conversione è riuscita, oppure null se la conversione è fallita. |

### Valore di ritorno

True se il testo è stato analizzato correttamente, altrimenti False.

## Osservazioni

Esempi: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Vedi anche

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


