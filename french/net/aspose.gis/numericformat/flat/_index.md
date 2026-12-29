---
title: "NumericFormat.Flat"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode NumericFormat. Convertit un nombre en texte à point fixe sans notation scientifique"
type: docs
weight: 20
url: /fr/net/aspose.gis/numericformat/flat/
---
## NumericFormat.Flat method

Convertit un nombre en texte à point fixe sans notation scientifique.

```csharp
public static NumericFormat Flat(int significantDigits)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| significantDigits | Int32 | Nombre de chiffres significatifs. La précision maximale disponible est "308" |

### Valeur de retour

Le spécificateur de précision d'arrondi.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | Le nombre de chiffres significatifs est inférieur à 0 ou supérieur à 308. |

## Remarques

En interne, le code génère des chaînes de nombres pour le WKT via : coordinate.ToString("0.##..", CultureInfo.InvariantCulture) décision.

### Voir aussi

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


