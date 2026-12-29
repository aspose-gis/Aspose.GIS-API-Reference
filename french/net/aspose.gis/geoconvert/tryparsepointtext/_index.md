---
title: "GeoConvert.TryParsePointText"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode GeoConvert. Convertit la chaîne contenant les coordonnées en objet IPoint. La valeur de retour indique si la conversion a réussi ou échoué"
type: docs
weight: 30
url: /fr/net/aspose.gis/geoconvert/tryparsepointtext/
---
## GeoConvert.TryParsePointText method

Convertit la chaîne contenant des coordonnées en objet IPoint. La valeur de retour indique si la conversion a réussi ou échoué.

```csharp
public static bool TryParsePointText(string text, out IPoint point)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| texte | String | Une chaîne qui contient des coordonnées à convertir. La chaîne doit contenir à la fois la latitude et la longitude. Les coordonnées doivent être séparées par un espace, une virgule ou un point-virgule. |
| point | IPoint& | Lorsque cette méthode retourne, elle contient l'objet IPoint avec les coordonnées analysées, si la conversion a réussi, ou null si la conversion a échoué. |

### Valeur de retour

Vrai si le texte a été analysé avec succès, sinon Faux.

## Remarques

Exemples : "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Voir aussi

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


