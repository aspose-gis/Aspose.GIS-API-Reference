---
title: "NumericFormat.General"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode NumericFormat. Convertit un nombre en la forme la plus compacte entre la notation à point fixe ou scientifique selon le type du nombre et la présence d'un spécificateur de précision. Recommandé d'utiliser"
type: docs
weight: 30
url: /fr/net/aspose.gis/numericformat/general/
---
## NumericFormat.General method

Convertit un nombre dans la notation la plus compacte, soit à point fixe, soit scientifique, selon le type du nombre et la présence d'un spécificateur de précision. Recommandé à l'utilisation.

```csharp
public static NumericFormat General(int precision = 0)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| précision | Int32 | La précision définit le nombre maximal de chiffres significatifs pouvant apparaître dans la chaîne résultat. Si la précision est zéro, la valeur "15" est utilisée. La précision maximale disponible est "17". |

### Valeur de retour

Le spécificateur de format général.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | Le nombre de chiffres significatifs est inférieur à 0 ou supérieur à 17. |

## Remarques

En interne, le code génère des chaînes numériques pour le WKT via : coordinate.ToString("G", CultureInfo.InvariantCulture).

### Voir aussi

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


