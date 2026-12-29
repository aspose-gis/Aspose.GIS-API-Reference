---
title: "Geometry.AsText"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Converte questa geometria nella sua rappresentazione WellKnown Text"
type: docs
weight: 130
url: /it/net/aspose.gis.geometries/geometry/astext/
---
## AsText() {#astext}

Trasforma questa geometria nella sua rappresentazione Well-Known Text.

```csharp
public string AsText()
```

### Valore di ritorno

Rappresentazione Well-Known Text di questa geometria.

## Osservazioni

L'output di questo metodo è nella variante Iso WKT. Il formato numerico predefinito è [`General`](../../../aspose.gis/numericformat/general/) (con precisione "0").

### Vedi anche

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

Trasforma questa geometria nella sua rappresentazione Well-Known Text.

```csharp
public string AsText(WktVariant variant)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| variante | WktVariant | Variante Well-Known Text da utilizzare. |

### Valore di ritorno

Rappresentazione Well-Known Text di questa geometria.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| NotSupportedException | La geometria non può essere rappresentata nella variante WKT richiesta. Attualmente ciò accade quando [`HasCurveGeometry`](../hascurvegeometry/) della geometria è `true` e la variante WKT è SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* non è un [`WktVariant`](../../wktvariant/) valido. |

## Osservazioni

Il formato numerico predefinito è [`General`](../../../aspose.gis/numericformat/general/) (con precisione "0").

### Vedi anche

* enum [WktVariant](../../wktvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

Trasforma questa geometria nella sua rappresentazione Well-Known Text.

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| variante | WktVariant | Variante Well-Known Text da utilizzare. |
| format | NumericFormat | Formato delle coordinate per la conversione in stringa. Vedi il [`NumericFormat`](../../../aspose.gis/numericformat/) per ottenerlo. |

### Valore di ritorno

Rappresentazione Well-Known Text di questa geometria.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| NotSupportedException | La geometria non può essere rappresentata nella variante WKT richiesta. Attualmente ciò accade quando [`HasCurveGeometry`](../hascurvegeometry/) della geometria è `true` e la variante WKT è SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* non è un [`WktVariant`](../../wktvariant/) valido. |

### Vedi anche

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


