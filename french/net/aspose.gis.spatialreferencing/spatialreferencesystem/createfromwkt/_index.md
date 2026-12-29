---
title: "SpatialReferenceSystem.CreateFromWkt"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode SpatialReferenceSystem. Crée un nouveau SpatialReferenceSystem basé sur la chaîne de texte WKT WellKnown Text."
type: docs
weight: 20
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/
---
## SpatialReferenceSystem.CreateFromWkt method

Crée un nouveau `SpatialReferenceSystem` basé sur une chaîne WKT (Well-Known Text).

```csharp
public static SpatialReferenceSystem CreateFromWkt(string wkt)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| wkt | String | Chaîne WKT. |

### Valeur de retour

Nouveau `SpatialReferenceSystem`.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| FormatException | La hiérarchie des valeurs wkt, leur ordre ou leurs types, est incorrecte. |
| NotSupportedException | L'élément racine WKT n'est pas supporté (par exemple, il s'agit de FITTED_CS). |

### Voir aussi

* method [TryCreateFromWkt](../trycreatefromwkt/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


