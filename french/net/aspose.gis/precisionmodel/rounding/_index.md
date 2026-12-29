---
title: "PrecisionModel.Rounding"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode PrecisionModel. Retourne un modèle de précision d'arrondi. Selon le modèle de précision d'arrondi, seul un nombre limité de chiffres est significatif"
type: docs
weight: 20
url: /fr/net/aspose.gis/precisionmodel/rounding/
---
## PrecisionModel.Rounding method

Renvoie un modèle de précision arrondi. Selon le modèle de précision arrondi, seul un nombre limité de chiffres est significatif.

```csharp
public static PrecisionModel Rounding(int significantDigits)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| significantDigits | Int32 | Nombre de chiffres significatifs. |

### Valeur de retour

Modèle de précision d'arrondi.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | Le nombre de chiffres significatifs est inférieur à 0 ou supérieur à 15. |

## Remarques

Lorsqu'il est appliqué à une coordonnée, le code suivant est utilisé pour réduire la précision :

```csharp
double rounded = Math.Round(value, significantDigits);
```

### Voir aussi

* class [PrecisionModel](../)
* namespace [Aspose.Gis](../../precisionmodel/)
* assembly [Aspose.GIS](../../../)


