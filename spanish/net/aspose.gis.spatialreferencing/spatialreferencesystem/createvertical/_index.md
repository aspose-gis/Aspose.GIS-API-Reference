---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "SpatialReferenceSystem método. Crea un SRS vertical"
type: docs
weight: 390
url: /es/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

Cree un SRS vertical.

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | String | Nombre del SRS. Si `null`. |
| verticalDatum | VerticalDatum | Datum a usar en SRS. |
| verticalUnit | Unit | Unidad a usar en SRS. Si `null`, se usará [`Meter`](../../unit/meter/). |
| verticalAxis | Eje | Eje con dirección "up" o "down", para usar en SRS. Si `null`, se usará el eje con dirección up. |
| identificador | Identificador | Identificador que se adjuntará al SRS. Adjuntar un Identificador no modificará otros parámetros del SRS. Depende de ti asegurar la consistencia del identificador y los parámetros del SRS. |

### Valor devuelto

Nuevo SRS vertical.

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | *verticalAxis* la dirección no es up ni down. |
| ArgumentNullException | Algunos de los parámetros requeridos son null. |

### Ver también

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


