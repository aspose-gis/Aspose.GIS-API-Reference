---
title: "Geometry.FromBinary"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Crea una geometria dalla sua rappresentazione WellKnown Binary"
type: docs
weight: 470
url: /it/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

Crea una geometria dalla sua rappresentazione Well-Known Binary.

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| wkb | Byte[] | Rappresentazione Well-Known Binary di una geometria. |

### Valore di ritorno

Una geometria rappresentata dall'argomento.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è nullo. |
| NotSupportedException | L'argomento rappresenta una geometria di tipo non supportato. |
| FormatException | L'argomento non è un Well-Known Binary valido. |

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

Crea una geometria dalla sua rappresentazione Well-Known Binary.

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| wkb | Byte[] | Rappresentazione Well-Known Binary di una geometria. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale da assegnare alla geometria. |

### Valore di ritorno

Una geometria rappresentata dall'argomento.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è nullo. |
| NotSupportedException | L'argomento rappresenta una geometria di tipo non supportato. |
| FormatException | L'argomento non è un Well-Known Binary valido. |

## Osservazioni

Se ci sono byte extra dopo la geometria viene sollevata un'eccezione FormatException.

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


