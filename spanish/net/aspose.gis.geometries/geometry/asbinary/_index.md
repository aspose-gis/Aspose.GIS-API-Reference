---
title: "Geometry.AsBinary"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Traduce esta geometría a su representación WellKnown Binary"
type: docs
weight: 110
url: /es/net/aspose.gis.geometries/geometry/asbinary/
---
## AsBinary() {#asbinary}

Traduce esta geometría a su representación Well-Known Binary.

```csharp
public byte[] AsBinary()
```

### Valor devuelto

Representación Well-Known Binary de esta geometría.

## Observaciones

La salida de este método está en la variante Iso WKB.

### Ver también

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

Traduce esta geometría a su representación Well-Known Binary.

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| variante | WkbVariant | Variante Well-Known Binary a usar. |

### Valor devuelto

Representación Well-Known Binary de esta geometría.

### Excepciones

| excepción | condición |
| --- | --- |
| NotSupportedException | Geometry no puede ser representada en la variante WKB solicitada. Actualmente esto ocurre cuando [`HasCurveGeometry`](../hascurvegeometry/) de la geometría es `true` y la variante WKB es SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variante* no es un [`WkbVariant`](../../wkbvariant/) válido. |

### Ver también

* enum [WkbVariant](../../wkbvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


