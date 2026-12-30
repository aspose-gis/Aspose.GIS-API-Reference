---
title: "SpatialReferenceSystem.CreateFromWkt"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método SpatialReferenceSystem. Crea un nuevo SpatialReferenceSystem basado en la cadena WKT WellKnown Text."
type: docs
weight: 20
url: /es/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/
---
## SpatialReferenceSystem.CreateFromWkt method

Crea un nuevo `SpatialReferenceSystem` basado en una cadena WKT (Well-Known Text).

```csharp
public static SpatialReferenceSystem CreateFromWkt(string wkt)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| wkt | String | Cadena WKT. |

### Valor devuelto

Nuevo `SpatialReferenceSystem`.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| FormatException | La jerarquía de valores wkt, su orden o tipos, es incorrecta. |
| NotSupportedException | El elemento raíz WKT no es compatible (por ejemplo, es FITTED_CS). |

### Ver también

* method [TryCreateFromWkt](../trycreatefromwkt/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


