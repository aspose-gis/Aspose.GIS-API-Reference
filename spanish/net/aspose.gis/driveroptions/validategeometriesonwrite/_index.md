---
title: "DriverOptions.ValidateGeometriesOnWrite"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad DriverOptions. Determina si las geometrías deben validarse cuando se añaden a la capa. Si se establece en true se llama a IsValid para cada geometría cuando se añade a la capa y, si la validación falla, IsValid es false y se lanza GisException"
type: docs
weight: 90
url: /es/net/aspose.gis/driveroptions/validategeometriesonwrite/
---
## DriverOptions.ValidateGeometriesOnWrite property

Determina si las geometrías deben validarse cuando se añaden a la capa. Si se establece en `true`, se llama a [`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/) para cada geometría cuando se añade a la capa, y si la validación falla ([`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/) es `false`), se lanza [`GisException`](../../gisexception/).

```csharp
public bool ValidateGeometriesOnWrite { get; set; }
```

## Observaciones

Esta es una opción de creación - no afecta la apertura.

### Ver también

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)


