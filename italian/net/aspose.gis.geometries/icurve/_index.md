---
title: "Interfaccia ICurve"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Interfaccia Aspose.Gis.Geometries.ICurve. Un'interfaccia per il tipo ICurve è una sequenza di punti"
type: docs
weight: 2760
url: /it/net/aspose.gis.geometries/icurve/
---
## ICurve interface

Un'interfaccia per il tipo ICurve `ICurve` è una sequenza di punti.

```csharp
public interface ICurve : IGeometry
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [EndPoint](../../aspose.gis.geometries/icurve/endpoint/) { get; } | Restituisce una copia del punto finale della curva. |
| [IsClosed](../../aspose.gis.geometries/icurve/isclosed/) { get; } | Restituisce un valore che indica se una curva è chiusa. Una curva è chiusa se il suo punto iniziale è uguale al punto finale. |
| [StartPoint](../../aspose.gis.geometries/icurve/startpoint/) { get; } | Restituisce una copia del punto iniziale della curva. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icurve/toeditable/)() | Ottiene una copia modificabile di questa geometria. |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry)() | Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` predefinita. |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry_1)(double) | Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` specificata. |

### Vedi anche

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


