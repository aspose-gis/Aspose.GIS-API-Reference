---
title: "TopoJsonOptions.ObjectNameAttribute"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété TopoJsonOptions. Nom de l'attribut qui reflète le nom de l'objet qui contient une feature."
type: docs
weight: 40
url: /fr/net/aspose.gis.formats.topojson/topojsonoptions/objectnameattribute/
---
## TopoJsonOptions.ObjectNameAttribute property

Nom de l'attribut qui reflète le nom de l'objet contenant une entité.

```csharp
public string ObjectNameAttribute { get; set; }
```

## Remarques

TopoJSON peut contenir un nombre quelconque d'objets nommés. Chaque objet peut contenir plusieurs features. Consultez la spécification TopoJSON pour plus de détails sur les objets nommés. Lors de la lecture de TopoJSON, cette propriété indique quel attribut doit refléter le nom de l'objet qui contient une feature. Lors de l'écriture de TopoJSON, cette propriété indique quel attribut doit être utilisé pour regrouper les features dans les objets. La valeur par défaut est "topojson_object_name".

### Voir aussi

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


