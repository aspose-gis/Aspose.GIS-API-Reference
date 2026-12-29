---
title: "Classe MultiStreamPath"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.MultiStreamPath. Cette classe fonctionne avec des formats qui contiennent plusieurs fichiers."
type: docs
weight: 3430
url: /fr/net/aspose.gis/multistreampath/
---
## MultiStreamPath class

Cette classe fonctionne avec des formats qui contiennent plusieurs fichiers.

```csharp
public class MultiStreamPath : AbstractPath, IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [MultiStreamPath](multistreampath/)(string, Dictionary&lt;string, Stream&gt;) | Créez une instance de `MultiStreamPath`. |

## Propriétés

| Nom | Description |
| --- | --- |
| override [Location](../../aspose.gis/multistreampath/location/) { get; } | Obtient une représentation sous forme de chaîne de l'emplacement de cet `AbstractPath`. |
| override [Separator](../../aspose.gis/multistreampath/separator/) { get; } | Obtient le caractère séparateur utilisé pour séparer les niveaux de répertoires de la chaîne [`Location`](./location/). |
| [StreamSet](../../aspose.gis/multistreampath/streamset/) { get; } | Un ensemble de flux réels qui sont associés à des noms de fichiers. |

## Méthodes

| Nom | Description |
| --- | --- |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Combine cet [`AbstractPath`](../abstractpath/) avec les composants de chemin spécifiés. |
| override [Delete](../../aspose.gis/multistreampath/delete/)() | Supprime le fichier pointé par ce chemin. |
| [Dispose](../../aspose.gis/multistreampath/dispose/)() | Détruit l'objet et son contenu. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Renvoie l'extension de ce [`AbstractPath`](../abstractpath/). |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Renvoie le nom de fichier et l'extension de ce [`AbstractPath`](../abstractpath/). |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Renvoie le nom de fichier de ce [`AbstractPath`](../abstractpath/) sans l'extension. |
| override [IsFile](../../aspose.gis/multistreampath/isfile/)() | Obtient une valeur indiquant si ce chemin pointe vers un fichier existant qui peut être ouvert en lecture. |
| override [ListDirectory](../../aspose.gis/multistreampath/listdirectory/)() | Renvoie les chemins situés à l'intérieur de ce `AbstractPath`, s'il s'agit d'un répertoire. |
| override [Open](../../aspose.gis/multistreampath/open/)(FileAccess) | Abstrait un ensemble de formats multi‑fichiers en streaming ouverts, un chemin pour accéder aux données. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Renvoie un nouveau [`AbstractPath`](../abstractpath/) avec l'extension de fichier modifiée à la valeur spécifiée. |

### Voir aussi

* class [AbstractPath](../abstractpath/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


