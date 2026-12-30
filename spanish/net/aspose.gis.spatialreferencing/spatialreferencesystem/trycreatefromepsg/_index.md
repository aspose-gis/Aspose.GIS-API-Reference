---
title: "SpatialReferenceSystem.TryCreateFromEpsg"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método SpatialReferenceSystem. Crea un sistema de referencia espacial basado en el código EPSG especificado."
type: docs
weight: 400
url: /es/net/aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/
---
## SpatialReferenceSystem.TryCreateFromEpsg method

Cree un sistema de referencia espacial basado en el código EPSG especificado.

```csharp
public static bool TryCreateFromEpsg(int epsg, out SpatialReferenceSystem value)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| epsg | Int32 | Código EPSG del sistema de referencia espacial. |
| valor | SpatialReferenceSystem& | Cuando este método devuelve `true`, contiene un SRS con el código EPSG especificado; de lo contrario, contiene `null`. |

### Valor devuelto

`true` si el código EPSG especificado es conocido y se creó el SRS; `false` de lo contrario.

### Ver también

* method [CreateFromEpsg](../createfromepsg/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


