---
title: "DriverOptions.ValidateGeometriesOnWrite"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "DriverOptions-Eigenschaft. Bestimmt, ob Geometrien validiert werden sollen, wenn sie zur Ebene hinzugefügt werden. Wenn sie auf true gesetzt ist, wird IsValid für jede Geometrie aufgerufen, wenn sie zur Ebene hinzugefügt wird, und wenn die Validierung fehlschlägt, ist IsValid false und es wird GisException ausgelöst."
type: docs
weight: 90
url: /de/net/aspose.gis/driveroptions/validategeometriesonwrite/
---
## DriverOptions.ValidateGeometriesOnWrite property

Bestimmt, ob Geometrien validiert werden sollen, wenn sie zur Ebene hinzugefügt werden. Wenn sie auf `true` gesetzt ist, wird [`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/) für jede Geometrie aufgerufen, wenn sie zur Ebene hinzugefügt wird, und wenn die Validierung fehlschlägt ([`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/) ist `false`), wird [`GisException`](../../gisexception/) ausgelöst.

```csharp
public bool ValidateGeometriesOnWrite { get; set; }
```

## Bemerkungen

Dies ist eine Erstellungsoption – sie wirkt sich nicht auf das Öffnen aus.

### Siehe auch

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)


