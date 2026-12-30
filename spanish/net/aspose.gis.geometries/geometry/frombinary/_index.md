---
title: "Geometry.FromBinary"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Crea una geometría a partir de su representación WellKnown Binary"
type: docs
weight: 470
url: /es/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

Crea una geometría a partir de su representación Well-Known Binary.

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| wkb | Byte[] | Representación Well-Known Binary de una geometría. |

### Valor devuelto

Una geometría representada por el argumento.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es nulo. |
| NotSupportedException | El argumento representa una geometría de tipo no soportado. |
| FormatException | El argumento no es un Well-Known Binary válido. |

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

Crea una geometría a partir de su representación Well-Known Binary.

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| wkb | Byte[] | Representación Well-Known Binary de una geometría. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial que se asignará a la geometría. |

### Valor devuelto

Una geometría representada por el argumento.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es nulo. |
| NotSupportedException | El argumento representa una geometría de tipo no soportado. |
| FormatException | El argumento no es un Well-Known Binary válido. |

## Observaciones

Si hay bytes adicionales después de la geometría se lanza una excepción FormatException.

### Ver también

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


