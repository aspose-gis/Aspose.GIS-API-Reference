---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo di FileGdbCoordinatePrecisionGrid. Crea un nuovo FileGdbCoordinatePrecisionGrid in modo che tutti i valori all'interno di un rettangolo siano rappresentabili"
type: docs
weight: 20
url: /it/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

Crea un nuovo `FileGdbCoordinatePrecisionGrid` in modo che tutti i valori all'interno di un rettangolo siano rappresentabili.

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| p1 | IPoint | Un angolo del rettangolo. |
| p2 | IPoint | Angolo opposto del rettangolo. Deve avere le stesse dimensioni di *p1*. |

### Valore di ritorno

Il `FileGdbCoordinatePrecisionGrid` in modo che tutti i valori all'interno di un rettangolo siano rappresentabili. I valori al di fuori del rettangolo non sono rappresentabili, quindi tutte le coordinate che verranno scritte nel layer FileGDB devono trovarsi all'interno del rettangolo.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| ArgumentException | *p1* e *p2* non formano un rettangolo valido non vuoto: *p1* o *p2* è vuoto. I flag 'HasZ' di *p1* non sono uguali al flag 'HasZ' di *p2* I flag 'HasM' di *p1* non sono uguali al flag 'HasM' di *p2* La coordinata 'X' di *p1* è uguale alla coordinata 'X' di *p2* La coordinata 'Y' di *p1* è uguale alla coordinata 'Y' di *p2* La coordinata 'Z' di *p1* è uguale alla coordinata 'Z' di *p2* La coordinata 'M' di *p1* è uguale alla coordinata 'M' di *p2* Qualsiasi coordinata è NaN o infinita. |

### Vedi anche

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


