---
title: "SpatialReferenceSystem.Validate"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método SpatialReferenceSystem. Determina si este SRS es válido."
type: docs
weight: 240
url: /es/net/aspose.gis.spatialreferencing/spatialreferencesystem/validate/
---
## SpatialReferenceSystem.Validate method

Determina si este SRS es válido.

```csharp
public abstract bool Validate(out string errorMessage)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| errorMessage | String& | Si el método devuelve `false`, esta es la descripción de la invalidez. |

### Valor devuelto

`true` si el SRS es válido, `false` en caso contrario.

## Observaciones

Un SRS válido debe tener un elipsoide válido. - Un SRS geográfico debe tener exactamente un eje Este/Oeste, exactamente un eje Norte/Sur, y un eje Opcional Arriba/Abajo (el eje opcional está presente cuando el SRS geográfico es un compuesto de un SRS geográfico 2D y un SRS vertical). - Un SRS proyectado debe tener exactamente un eje Este/Oeste, exactamente un eje Norte/Sur, y un eje Opcional Arriba/Abajo (el eje opcional está presente cuando el SRS proyectado es un compuesto de un SRS geográfico 2D y un SRS vertical). - Un SRS geocéntrico debe tener exactamente un eje Este/Oeste, exactamente un eje Norte/Sur y exactamente un eje Otro. - Un SRS vertical debe tener exactamente un eje Arriba/Abajo. - Un SRS local debe tener al menos un eje. Las direcciones de los ejes no se miden. - Un SRS compuesto debe ser una combinación de un SRS Geográfico/Proyectado válido y un SRS Vertical válido.

### Ver también

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


