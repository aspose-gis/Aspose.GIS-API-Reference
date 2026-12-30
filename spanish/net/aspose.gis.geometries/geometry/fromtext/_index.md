---
title: "Geometry.FromText"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método de Geometry. Crea una geometría a partir de su representación WellKnown Text."
type: docs
weight: 480
url: /es/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

Crea una geometría a partir de su representación Well-Known Text.

```csharp
public static IGeometry FromText(string wkt)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| wkt | String | Representación Well-Known Text de una geometría. |

### Valor devuelto

Una geometría representada por el argumento.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es nulo. |
| NotSupportedException | El argumento representa una geometría de tipo no soportado. |
| FormatException | El argumento no es un Well-Known Text válido. |

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

Crea una geometría a partir de su representación Well-Known Text.

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| wkt | String | Representación Well-Known Text de una geometría. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial que se asignará a la geometría. |

### Valor devuelto

Una geometría representada por el argumento.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es nulo. |
| NotSupportedException | El argumento representa una geometría de tipo no soportado. |
| FormatException | El argumento no es un Well-Known Text válido. |

### Ver también

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


