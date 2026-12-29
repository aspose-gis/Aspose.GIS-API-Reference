---
title: "Extent.Contains"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Extent. Determina se questa estensione contiene una coordinata definita dagli argomenti"
type: docs
weight: 120
url: /it/net/aspose.gis/extent/contains/
---
## Contains(double, double) {#contains_2}

Determina se questa estensione contiene una coordinata definita dagli argomenti.

```csharp
public bool Contains(double x, double y)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| x | Double | X della coordinata. |
| y | Double | Y della coordinata. |

### Valore di ritorno

Valore, che indica se la coordinata è all'interno del riquadro delimitante.

## Osservazioni

Le coordinate situate sui limiti di questo [`Extent`](../) sono considerate contenute da questo [`Extent`](../).

### Vedi anche

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(Extent) {#contains}

Determina se questa estensione contiene l'argomento.

```csharp
public bool Contains(Extent extent)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| estensione | Estensione | Un altro extent. |

### Valore di ritorno

Valore, che indica se questa estensione contiene l'argomento.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Il [`SpatialReferenceSystem`](../spatialreferencesystem/) di questo extent e dell'argomento non sono entrambi `null` e non sono uguali tra loro. |

## Osservazioni

Le coordinate situate sui limiti di questo [`Extent`](../) sono considerate contenute da questo [`Extent`](../). Per questo motivo, le estensioni uguali sono considerate contenere l'una l'altra.

### Vedi anche

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(IGeometry) {#contains_1}

Determina se questa estensione contiene l'argomento.

```csharp
public bool Contains(IGeometry geometry)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| geometria | IGeometry | Una geometria per testare il contenimento. |

### Valore di ritorno

Valore, che indica se questa estensione contiene l'argomento.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | Il [`SpatialReferenceSystem`](../spatialreferencesystem/) di questo extent e dell'argomento non sono entrambi `null` e non sono uguali tra loro. |

## Osservazioni

Le coordinate situate sui limiti di questo [`Extent`](../) sono considerate contenute da questo [`Extent`](../).

### Vedi anche

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


