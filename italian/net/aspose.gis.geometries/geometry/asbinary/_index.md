---
title: "Geometry.AsBinary"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Converte questa geometria nella sua rappresentazione WellKnown Binary"
type: docs
weight: 110
url: /it/net/aspose.gis.geometries/geometry/asbinary/
---
## AsBinary() {#asbinary}

Trasforma questa geometria nella sua rappresentazione Well-Known Binary.

```csharp
public byte[] AsBinary()
```

### Valore di ritorno

Rappresentazione Well-Known Binary di questa geometria.

## Osservazioni

L'output di questo metodo è nella variante Iso WKB.

### Vedi anche

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

Trasforma questa geometria nella sua rappresentazione Well-Known Binary.

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| variante | WkbVariant | Variante Well-Known Binary da utilizzare. |

### Valore di ritorno

Rappresentazione Well-Known Binary di questa geometria.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| NotSupportedException | Geometry non può essere rappresentata nella variante WKB richiesta. Attualmente ciò accade quando [`HasCurveGeometry`](../hascurvegeometry/) della geometria è `true` e la variante WKB è SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* non è un [`WkbVariant`](../../wkbvariant/) valido. |

### Vedi anche

* enum [WkbVariant](../../wkbvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


