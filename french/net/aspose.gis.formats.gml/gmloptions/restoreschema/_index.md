---
title: "GmlOptions.RestoreSchema"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété GmlOptions. Détermine si Aspose.GIS est autorisé à analyser les attributs dans un fichier Gml dont le schéma XML est manquant ou ne peut pas être chargé. Si réglé sur true, le lecteur Aspose.GIS n'exige pas la présence d'un schéma XML. La valeur par défaut est false"
type: docs
weight: 40
url: /fr/net/aspose.gis.formats.gml/gmloptions/restoreschema/
---
## GmlOptions.RestoreSchema property

Détermine si Aspose.GIS est autorisé à analyser les attributs dans un fichier Gml dont le schéma XML est manquant ou ne peut pas être chargé. Si la valeur est `true`, le lecteur Aspose.GIS ne nécessite pas la présence d'un schéma XML. La valeur par défaut est `false`.

```csharp
public bool RestoreSchema { get; set; }
```

## Remarques

Le pilote tente d'analyser automatiquement les classes d'entités et leurs propriétés associées en parcourant le fichier et en recherchant des objets « connus » pour déterminer l'organisation. Bien que cette approche soit sujette aux erreurs, elle a l'avantage de fonctionner pour les fichiers GML même si le schéma XML associé a été perdu ou ne peut pas être chargé depuis Internet.

### Voir aussi

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


