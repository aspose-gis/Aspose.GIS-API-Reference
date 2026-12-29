---
title: "DriverOptions.ValidateGeometriesOnWrite"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà DriverOptions. Determina se le geometrie devono essere validate quando vengono aggiunte al livello. Se impostato su true, IsValid viene chiamato per ogni geometria quando è aggiunta al livello e se la validazione fallisce IsValid è false e viene lanciata GisException."
type: docs
weight: 90
url: /it/net/aspose.gis/driveroptions/validategeometriesonwrite/
---
## DriverOptions.ValidateGeometriesOnWrite property

Determina se le geometrie devono essere validate quando vengono aggiunte al livello. Se impostato su `true`, [`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/) viene chiamato per ogni geometria quando è aggiunta al livello, e se la validazione fallisce ([`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/) è `false`), viene lanciato [`GisException`](../../gisexception/).

```csharp
public bool ValidateGeometriesOnWrite { get; set; }
```

## Osservazioni

Questa è un'opzione di creazione - non influisce sull'apertura.

### Vedi anche

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)


