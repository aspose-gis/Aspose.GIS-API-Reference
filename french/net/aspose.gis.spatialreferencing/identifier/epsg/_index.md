---
title: "Identifier.Epsg"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Identifier. Crée un nouvel Identifier qui représente un identifiant EPSG avec le code epsgCode"
type: docs
weight: 20
url: /fr/net/aspose.gis.spatialreferencing/identifier/epsg/
---
## Identifier.Epsg method

Crée un nouvel Identifier qui représente l'identifiant EPSG avec le code *epsgCode*.

```csharp
public static Identifier Epsg(int epsgCode)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| epsgCode | Int32 | Code EPSG. |

### Valeur de retour

Nouvel identifiant avec [`AuthorityName`](../authorityname/) "EPSG" et [`AuthorityUniqueIdentifier`](../authorityuniqueidentifier/)*epsgCode*. Si *epsgCode* est inférieur à 0 - renvoie `null`;

### Voir aussi

* class [Identifier](../)
* namespace [Aspose.Gis.SpatialReferencing](../../identifier/)
* assembly [Aspose.GIS](../../../)


