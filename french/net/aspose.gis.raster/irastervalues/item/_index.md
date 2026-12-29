---
title: "IRasterValues.Item"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété IRasterValues. Obtient la valeur de la bande sous forme de type double"
type: docs
weight: 10
url: /fr/net/aspose.gis.raster/irastervalues/item/
---
## IRasterValues indexer

Obtient la valeur de la bande en tant que type `double`.

```csharp
public double this[int bandIndex] { get; }
```

| Paramètre | Description |
| --- | --- |
| bandIndex | L'index de la bande. Le comptage commence à 0. |

### Valeur de retour

Les valeurs converties.

## Remarques

Si le type de bande est RawBits, envisagez d'utiliser la méthode [`AsRawBits`](../asrawbits/) pour éviter les exceptions.

### Voir aussi

* interface [IRasterValues](../)
* namespace [Aspose.Gis.Raster](../../irastervalues/)
* assembly [Aspose.GIS](../../../)


