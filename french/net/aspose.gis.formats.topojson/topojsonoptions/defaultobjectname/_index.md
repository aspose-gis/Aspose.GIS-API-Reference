---
title: "TopoJsonOptions.DefaultObjectName"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété TopoJsonOptions. Nom de l'objet où les features sont placées par défaut."
type: docs
weight: 20
url: /fr/net/aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/
---
## TopoJsonOptions.DefaultObjectName property

Nom de l'objet où les entités sont placées par défaut.

```csharp
public string DefaultObjectName { get; set; }
```

## Remarques

Il s'agit d'une option d'écriture - elle n'affecte pas la lecture. TopoJSON peut contenir un nombre quelconque d'objets nommés. Chaque objet peut contenir plusieurs features. Pour spécifier dans quel objet placer votre feature, utilisez la propriété [`ObjectNameAttribute`](../objectnameattribute/). Si l'attribut nommé [`ObjectNameAttribute`](../objectnameattribute/) est `null` ou non défini pour une feature, cette feature est ajoutée à l'objet nommé `DefaultObjectName`. Si l'attribut nommé [`ObjectNameAttribute`](../objectnameattribute/) n'est pas présent dans la collection [`Attributes`](../../../aspose.gis/vectorlayer/attributes/), toutes les features sont placées dans l'objet nommé [`ObjectNameAttribute`](../objectnameattribute/). La valeur par défaut est "unnamed".

### Voir aussi

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


