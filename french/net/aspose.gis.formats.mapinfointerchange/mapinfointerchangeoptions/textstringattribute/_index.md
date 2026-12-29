---
title: "MapInfoInterchangeOptions.TextStringAttribute"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété MapInfoInterchangeOptions. Spécifie le nom de l'attribut qui représente le texte de l'objet graphique Text"
type: docs
weight: 20
url: /fr/net/aspose.gis.formats.mapinfointerchange/mapinfointerchangeoptions/textstringattribute/
---
## MapInfoInterchangeOptions.TextStringAttribute property

Spécifie le nom de l'attribut qui représente le texte de l'objet graphique 'Text'.

```csharp
public string TextStringAttribute { get; set; }
```

## Remarques

Le format d'échange MapInfo spécifie un objet graphique de type 'Text'. L'objet graphique 'Text' représente une étiquette sur une carte. Nous exportons les objets graphiques 'Text' en tant que [`Feature`](../../../aspose.gis/feature/) avec une géométrie [`Polygon`](../../../aspose.gis.geometries/polygon/) qui délimite l'étiquette. Le texte de l'étiquette est exporté en tant que [`FeatureAttribute`](../../../aspose.gis/featureattribute/). Cette propriété spécifie le nom de l'attribut utilisé pour exporter le texte de l'étiquette. La valeur par défaut est `\"textstring\"`.

### Voir aussi

* class [MapInfoInterchangeOptions](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangeoptions/)
* assembly [Aspose.GIS](../../../)


