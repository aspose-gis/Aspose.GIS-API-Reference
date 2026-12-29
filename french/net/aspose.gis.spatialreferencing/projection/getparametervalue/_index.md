---
title: "Projection.GetParameterValue"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Projection. Obtient le paramètre avec le nom spécifié de cette projection"
type: docs
weight: 40
url: /fr/net/aspose.gis.spatialreferencing/projection/getparametervalue/
---
## Projection.GetParameterValue method

Obtient le paramètre avec le nom spécifié de cette projection.

```csharp
public double GetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| nom | String | Nom du paramètre. |
| type | ParameterType | Type de paramètre. Définit le facteur d'unité qui sera appliqué : si le type est Linear alors [`LinearParametersUnit`](../linearparametersunit/) sera appliqué et le résultat sera en mètres. si le type est Angular alors [`AngularParametersUnit`](../angularparametersunit/) sera appliqué et le résultat sera en radians. si le type est Other la valeur du paramètre sera retournée 'as is'. |

### Valeur de retour

Paramètre avec le nom spécifié.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est nul. |
| InvalidOperationException | Il n'existe aucun paramètre avec ce nom. |

### Voir aussi

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


