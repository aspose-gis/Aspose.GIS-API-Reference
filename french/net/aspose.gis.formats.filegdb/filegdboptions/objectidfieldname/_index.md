---
title: "FileGdbOptions.ObjectIdFieldName"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété FileGdbOptions. Nom du champ d'identifiant d'objet"
type: docs
weight: 90
url: /fr/net/aspose.gis.formats.filegdb/filegdboptions/objectidfieldname/
---
## FileGdbOptions.ObjectIdFieldName property

Nom du champ ID d'objet.

```csharp
public string ObjectIdFieldName { get; set; }
```

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | La valeur n'est pas un nom de champ valide. Un nom de champ valide doit : Ne pas être `null` et ne pas être vide Commencer par une lettre latine ou un souligné Contenir uniquement des lettres latines, des chiffres ou des soulignés |

## Remarques

Il s'agit d'une option de création et elle n'affecte pas la lecture et la modification. Définit le nom du champ d'identifiant d'objet (colonne). La valeur par défaut est "OBJECTID". Si un attribut dans [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) a un nom égal à la valeur de cette propriété, alors cet attribut est renommé.

### Voir aussi

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


