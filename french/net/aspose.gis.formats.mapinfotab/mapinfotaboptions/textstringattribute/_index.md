---
title: "MapInfoTabOptions.TextStringAttribute"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété MapInfoTabOptions. Spécifie le nom de l'attribut qui représente le texte de l'objet graphique Text."
type: docs
weight: 40
url: /fr/net/aspose.gis.formats.mapinfotab/mapinfotaboptions/textstringattribute/
---
## MapInfoTabOptions.TextStringAttribute property

Spécifie le nom de l'attribut qui représente le texte de l'objet graphique 'Text'.

```csharp
public string TextStringAttribute { get; set; }
```

## Remarques

Le format MapInfo Tab spécifie un objet graphique de type « Text ». L'objet graphique « Text » représente une étiquette sur une carte. Nous exportons les objets graphiques « Text » en tant que [`Feature`](../../../aspose.gis/feature/) avec une géométrie [`Polygon`](../../../aspose.gis.geometries/polygon/) qui délimite l'étiquette. Le texte de l'étiquette est exporté en tant que [`FeatureAttribute`](../../../aspose.gis/featureattribute/). Cette propriété spécifie le nom de l'attribut utilisé pour exporter le texte de l'étiquette. La valeur par défaut est `\"textstring\"`.

### Voir aussi

* class [MapInfoTabOptions](../)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../mapinfotaboptions/)
* assembly [Aspose.GIS](../../../)


