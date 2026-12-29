---
title: "GeoConvert.ParsePointText"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo GeoConvert. Converte la stringa che contiene coordinate in un oggetto IPoint"
type: docs
weight: 20
url: /it/net/aspose.gis/geoconvert/parsepointtext/
---
## GeoConvert.ParsePointText method

Converte la stringa che contiene coordinate in un oggetto IPoint.

```csharp
public static IPoint ParsePointText(string text)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| testo | String | Una stringa che contiene coordinate da convertire. La stringa deve contenere sia la latitudine che la longitudine. Le coordinate devono essere separate da spazi, da virgola o da punto e virgola. |

### Valore di ritorno

Oggetto IPoint con coordinate equivalenti alla stringa di input.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| [GisException](../../gisexception/) |  |

## Osservazioni

Esempi: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Vedi anche

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


