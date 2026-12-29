---
title: "GmlOptions.SchemaLocation"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété GmlOptions. Liste d'URI séparés par des espaces. Le premier URI de chaque paire est l'URI de l'espace de noms, le second URI est le chemin vers le schéma XML de l'espace de noms. Si réglé sur null, GmlDriver essaiera de lire schemaLocation depuis l'élément racine du document. La valeur par défaut est null."
type: docs
weight: 50
url: /fr/net/aspose.gis.formats.gml/gmloptions/schemalocation/
---
## GmlOptions.SchemaLocation property

Liste d'URI séparés par des espaces. Le premier URI de chaque paire est l'URI de l'espace de noms, le second URI est le chemin vers le schéma XML de l'espace de noms. Si réglé sur `null`, [`GmlDriver`](../../gmldriver/) essaiera de lire schemaLocation depuis l'élément racine du document. La valeur par défaut est `null`.

```csharp
public string SchemaLocation { get; set; }
```

## Remarques

Aspose.GIS utilise le schéma XML du fichier GML afin de créer [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/). Par défaut, l'emplacement du schéma est extrait de l'attribut schemaLocation. S'il n'existe pas ou s'il pointe vers un emplacement invalide, Aspose.GIS échouera à lire le fichier GML. Dans ce cas, définissez cette option afin qu'Aspose.GIS puisse charger le schéma.

## Exemples

"http://site.com/namespace http://site.com/schema.xsd"

### Voir aussi

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


