---
title: "Geometry.AsText"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Traduce esta geometría a su representación WellKnown Text"
type: docs
weight: 130
url: /es/net/aspose.gis.geometries/geometry/astext/
---
## AsText() {#astext}

Traduce esta geometría a su representación Well-Known Text.

```csharp
public string AsText()
```

### Valor devuelto

Representación Well-Known Text de esta geometría.

## Observaciones

La salida de este método está en la variante Iso WKT. El formato numérico predeterminado es [`General`](../../../aspose.gis/numericformat/general/) (con precisión "0").

### Ver también

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

Traduce esta geometría a su representación Well-Known Text.

```csharp
public string AsText(WktVariant variant)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| variante | WktVariant | Variante Well-Known Text a usar. |

### Valor devuelto

Representación Well-Known Text de esta geometría.

### Excepciones

| excepción | condición |
| --- | --- |
| NotSupportedException | La geometría no puede representarse en la variante WKT solicitada. Actualmente esto ocurre cuando [`HasCurveGeometry`](../hascurvegeometry/) de la geometría es `true` y la variante WKT es SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* no es un [`WktVariant`](../../wktvariant/) válido. |

## Observaciones

El formato numérico predeterminado es [`General`](../../../aspose.gis/numericformat/general/) (con precisión "0").

### Ver también

* enum [WktVariant](../../wktvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

Traduce esta geometría a su representación Well-Known Text.

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| variante | WktVariant | Variante Well-Known Text a usar. |
| format | NumericFormat | Formato de coordenadas para conversión a cadena. Consulte el [`NumericFormat`](../../../aspose.gis/numericformat/) para obtenerlo. |

### Valor devuelto

Representación Well-Known Text de esta geometría.

### Excepciones

| excepción | condición |
| --- | --- |
| NotSupportedException | La geometría no puede representarse en la variante WKT solicitada. Actualmente esto ocurre cuando [`HasCurveGeometry`](../hascurvegeometry/) de la geometría es `true` y la variante WKT es SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* no es un [`WktVariant`](../../wktvariant/) válido. |

### Ver también

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


