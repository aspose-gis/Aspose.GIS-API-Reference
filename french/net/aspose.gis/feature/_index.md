---
title: "Classe Feature"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Feature. Une entité géographique composée d'une géométrie et d'attributs définis par l'utilisateur"
type: docs
weight: 1620
url: /fr/net/aspose.gis/feature/
---
## Feature class

Une entité géographique composée d'une géométrie et d'attributs définis par l'utilisateur.

```csharp
public class Feature
```

## Propriétés

| Nom | Description |
| --- | --- |
| [Geometry](../../aspose.gis/feature/geometry/) { get; set; } | Obtient ou définit la géométrie de l'entité. Ne peut pas être `null`, utilisez [`Null`](../../aspose.gis.geometries/geometry/null/) pour indiquer une géométrie manquante. |

## Méthodes

| Nom | Description |
| --- | --- |
| [CopyValues](../../aspose.gis/feature/copyvalues/)(Feature) | Copie les valeurs des attributs d'une autre entité. |
| [GetValue](../../aspose.gis/feature/getvalue/#getvalue)(string) | Obtient la valeur d'un attribut. |
| [GetValue&lt;T&gt;](../../aspose.gis/feature/getvalue/#getvalue_1)(string) | Obtient la valeur d'un attribut. |
| [GetValueOrDefault](../../aspose.gis/feature/getvalueordefault/#getvalueordefault)(string, object) | Obtient la valeur d'un attribut, ou [`DefaultValue`](../featureattribute/defaultvalue/) si la valeur n'est pas définie ou `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_1)(string) | Obtient la valeur d'un attribut, ou [`DefaultValue`](../featureattribute/defaultvalue/) si la valeur n'est pas définie ou `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_2)(string, object) | Obtient la valeur d'un attribut, ou [`DefaultValue`](../featureattribute/defaultvalue/) si la valeur n'est pas définie ou `null`. |
| [GetValues](../../aspose.gis/feature/getvalues/)(object[], object) | Renvoie les valeurs de tous les attributs dans un tableau. |
| [GetValuesDump](../../aspose.gis/feature/getvaluesdump/)(object) | Renvoie les valeurs de tous les attributs dans un tableau. Envisagez d'utiliser la méthode [`GetValues`](./getvalues/) pour éviter une allocation mémoire supplémentaire. |
| [GetValuesList&lt;T&gt;](../../aspose.gis/feature/getvalueslist/)(string, string, int) | Obtient les valeurs d'une séquence d'attributs sous forme de liste. |
| [IsValueNull](../../aspose.gis/feature/isvaluenull/)(string) | Détermine si l'attribut spécifié a été explicitement défini sur la valeur `null`. |
| [IsValueSet](../../aspose.gis/feature/isvalueset/)(string) | Vérifie si la valeur de l'attribut est définie dans cette entité. |
| [SetValue&lt;T&gt;](../../aspose.gis/feature/setvalue/)(string, T) | Définit une nouvelle valeur pour un attribut. |
| [SetValueNull](../../aspose.gis/feature/setvaluenull/)(string) | Définit la valeur de l'attribut sur `null`. |
| [SetValues](../../aspose.gis/feature/setvalues/)(object[]) | Définit de nouvelles valeurs pour tous les attributs. Envisagez également d'utiliser la méthode [`CopyValues`](./copyvalues/) pour simplifier la définition des valeurs en un seul appel. |
| [UnsetValue](../../aspose.gis/feature/unsetvalue/)(string) | Supprime la valeur de l'attribut de cette entité. |

### Voir aussi

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


