---
title: "SpatialReferenceSystem.Validate"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode SpatialReferenceSystem. Détermine si ce SRS est valide"
type: docs
weight: 240
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystem/validate/
---
## SpatialReferenceSystem.Validate method

Déterminez si ce SRS est valide.

```csharp
public abstract bool Validate(out string errorMessage)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| errorMessage | String& | Si la méthode renvoie `false`, alors voici la description de l'invalidité. |

### Valeur de retour

`true` si le SRS est valide, `false` sinon.

## Remarques

SRS valide doit avoir un ellipsoïde valide. - SRS géographique doit avoir exactement un axe Est/Ouest, exactement un axe Nord/Sud, et un axe Optionnel Haut/Bas (l'axe optionnel est présent lorsque le SRS géographique est un composé d'un SRS géographique 2D et d'un SRS vertical). - SRS projeté doit avoir exactement un axe Est/Ouest, exactement un axe Nord/Sud, et un axe Optionnel Haut/Bas (l'axe optionnel est présent lorsque le SRS projeté est un composé d'un SRS géographique 2D et d'un SRS vertical). - SRS géocentrique doit avoir exactement un axe Est/Ouest, exactement un axe Nord/Sud et exactement un autre axe. - SRS vertical doit avoir exactement un axe Haut/Bas. - SRS local doit avoir au moins un axe. Les directions des axes ne sont pas mesurées. - SRS composé doit être une combinaison d'un SRS Géographique/Projeté valide et d'un SRS Vertical valide.

### Voir aussi

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


