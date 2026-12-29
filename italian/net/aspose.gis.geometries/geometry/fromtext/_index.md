---
title: "Geometry.FromText"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Crea una geometria dalla sua rappresentazione WellKnown Text."
type: docs
weight: 480
url: /it/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

Crea una geometria dalla sua rappresentazione Well-Known Text.

```csharp
public static IGeometry FromText(string wkt)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| wkt | String | Rappresentazione Well-Known Text di una geometria. |

### Valore di ritorno

Una geometria rappresentata dall'argomento.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è nullo. |
| NotSupportedException | L'argomento rappresenta una geometria di tipo non supportato. |
| FormatException | L'argomento non è un Well-Known Text valido. |

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

Crea una geometria dalla sua rappresentazione Well-Known Text.

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| wkt | String | Rappresentazione Well-Known Text di una geometria. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale da assegnare alla geometria. |

### Valore di ritorno

Una geometria rappresentata dall'argomento.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è nullo. |
| NotSupportedException | L'argomento rappresenta una geometria di tipo non supportato. |
| FormatException | L'argomento non è un Well-Known Text valido. |

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


