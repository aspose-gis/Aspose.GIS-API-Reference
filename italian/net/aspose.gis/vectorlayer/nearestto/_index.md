---
title: "VectorLayer.NearestTo"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo VectorLayer. Ottiene la feature più vicina alla coordinata fornita"
type: docs
weight: 170
url: /it/net/aspose.gis/vectorlayer/nearestto/
---
## NearestTo(double, double) {#nearestto_1}

Restituisce la feature più vicina alla coordinata fornita.

```csharp
public Feature NearestTo(double x, double y)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| x | Double | X della coordinata. |
| y | Double | Y della coordinata. |

### Valore di ritorno

La feature più vicina alla coordinata fornita.

### Vedi anche

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## NearestTo(IPoint) {#nearestto}

Restituisce la feature più vicina al punto fornito.

```csharp
public Feature NearestTo(IPoint point)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| punto | IPoint | Il punto. |

### Valore di ritorno

La feature più vicina al punto fornito.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il punto è `null`. |
| ArgumentException | Il punto è vuoto o non valido. |

### Vedi anche

* class [Feature](../../feature/)
* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


