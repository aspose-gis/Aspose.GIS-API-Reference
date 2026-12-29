---
title: "Enum SpatialReferenceSystemMode"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Aspose.Gis.SpatialReferenceSystemMode enum. Specifica una modalità di scrittura del Sistema di Riferimento Spaziale SRS nel database se è un SRS sconosciuto"
type: docs
weight: 4470
url: /it/net/aspose.gis/spatialreferencesystemmode/
---
## SpatialReferenceSystemMode enumeration

Specifica una modalità di scrittura del Sistema di Riferimento Spaziale (SRS) nel database se è un SRS sconosciuto.

```csharp
public enum SpatialReferenceSystemMode
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| ThrowException | `0` | Genera eccezioni se è un SRS sconosciuto per il database. |
| WriteInSystemTable | `1` | Scrivi le informazioni SRS nella tabella di sistema se è un SRS sconosciuto per il database. |
| SetupToZero | `2` | Imposta il SRID di una geometria a 'zero' se è un SRS sconosciuto per il database. |

### Vedi anche

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


