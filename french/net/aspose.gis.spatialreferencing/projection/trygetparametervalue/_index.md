---
title: "Projection.TryGetParameterValue"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Projection. Obtient le paramètre avec le nom spécifié de cette projection. Si aucun paramètre de ce type n'existe, retourne null"
type: docs
weight: 60
url: /fr/net/aspose.gis.spatialreferencing/projection/trygetparametervalue/
---
## Projection.TryGetParameterValue method

Obtient le paramètre avec le nom spécifié de cette projection. S'il n'existe aucun paramètre de ce type - renvoie `null`.

```csharp
public double? TryGetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| nom | String | Nom du paramètre. |
| type | ParameterType | Type de paramètre. Définit le facteur d'unité qui sera appliqué : si le type est Linear alors [`LinearParametersUnit`](../linearparametersunit/) sera appliqué et le résultat sera en mètres. si le type est Angular alors [`AngularParametersUnit`](../angularparametersunit/) sera appliqué et le résultat sera en radians. si le type est Other la valeur du paramètre sera retournée 'as is'. |

### Valeur de retour

Paramètre avec le nom spécifié ou `null` s'il n'est pas présent.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est nul. |

### Voir aussi

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


