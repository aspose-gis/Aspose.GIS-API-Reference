---
title: "Extent.Intersects"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Extent. Determina se questo extent interseca l'argomento"
type: docs
weight: 190
url: /it/net/aspose.gis/extent/intersects/
---
## Intersects(Extent) {#intersects}

Determina se questa estensione interseca l'argomento.

```csharp
public bool Intersects(Extent extent)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| estensione | Estensione | Un altro extent. |

### Valore di ritorno

Valore, che indica se questo extent interseca l'argomento.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Il [`SpatialReferenceSystem`](../spatialreferencesystem/) di questo extent e dell'argomento non sono entrambi `null` e non sono uguali tra loro. |

### Vedi anche

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Determina se questa estensione interseca l'argomento.

```csharp
public bool Intersects(IGeometry geometry)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| geometria | IGeometry | Una geometria da testare per l'intersezione |

### Valore di ritorno

Valore, che indica se questo extent interseca l'argomento.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Il [`SpatialReferenceSystem`](../spatialreferencesystem/) di questo extent e dell'argomento non sono entrambi `null` e non sono uguali tra loro. |

### Vedi anche

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


