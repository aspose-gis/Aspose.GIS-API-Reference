---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode FileGdbCoordinatePrecisionGrid. Crée un nouveau FileGdbCoordinatePrecisionGrid de sorte que toutes les valeurs à l'intérieur d'un rectangle soient représentables"
type: docs
weight: 20
url: /fr/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

Crée un nouveau `FileGdbCoordinatePrecisionGrid` de sorte que toutes les valeurs à l'intérieur d'un rectangle soient représentables.

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| p1 | IPoint | Un coin du rectangle. |
| p2 | IPoint | Coin opposé du rectangle. Doit avoir les mêmes dimensions que *p1*. |

### Valeur de retour

Le `FileGdbCoordinatePrecisionGrid` de sorte que toutes les valeurs à l'intérieur d'un rectangle soient représentables. Les valeurs en dehors du rectangle ne sont pas représentables, ainsi toutes les coordonnées qui seront écrites dans la couche FileGDB doivent être à l'intérieur du rectangle.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | *p1* et *p2* ne forment pas un rectangle valide non vide : *p1* ou *p2* est vide. Les indicateurs 'HasZ' de *p1* ne sont pas égaux à l'indicateur 'HasZ' de *p2* Les indicateurs 'HasM' de *p1* ne sont pas égaux à l'indicateur 'HasM' de *p2* La coordonnée 'X' de *p1* est égale à la coordonnée 'X' de *p2* La coordonnée 'Y' de *p1* est égale à la coordonnée 'Y' de *p2* La coordonnée 'Z' de *p1* est égale à la coordonnée 'Z' de *p2* La coordonnée 'M' de *p1* est égale à la coordonnée 'M' de *p2* Toute coordonnée est NaN ou infinie. |

### Voir aussi

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


