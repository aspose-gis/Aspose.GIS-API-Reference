---
title: "Classe AbstractPath"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.AbstractPath. Un AbstractPath est une classe de base pour les classes qui spécifient un emplacement unique dans un environnement similaire à un système de fichiers, comme un système de fichiers local, un stockage de fichiers distant ou une archive ZIP, entre autres."
type: docs
weight: 10
url: /fr/net/aspose.gis/abstractpath/
---
## AbstractPath class

Un `AbstractPath` est une classe de base pour les classes qui spécifient un emplacement unique dans un environnement similaire à un système de fichiers, comme un système de fichiers local, un stockage de fichiers distant ou une archive ZIP, entre autres.

```csharp
public abstract class AbstractPath
```

## Propriétés

| Nom | Description |
| --- | --- |
| abstract [Location](../../aspose.gis/abstractpath/location/) { get; } | Obtient une représentation sous forme de chaîne de l'emplacement de cet `AbstractPath`. |
| abstract [Separator](../../aspose.gis/abstractpath/separator/) { get; } | Obtient le caractère séparateur utilisé pour séparer les niveaux de répertoires de la chaîne [`Location`](./location/). |

## Méthodes

| Nom | Description |
| --- | --- |
| static [FromLocalPath](../../aspose.gis/abstractpath/fromlocalpath/)(string) | Crée un `AbstractPath` qui représente un emplacement sur le système de fichiers local. |
| static [FromStream](../../aspose.gis/abstractpath/fromstream/)(Stream) | Crée un `AbstractPath` à partir d'un flux. |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Combine ce `AbstractPath` avec les composants de chemin spécifiés. |
| abstract [Delete](../../aspose.gis/abstractpath/delete/)() | Supprime le fichier pointé par ce chemin. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Renvoie l'extension de ce `AbstractPath`. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Renvoie le nom de fichier et l'extension de ce `AbstractPath`. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Renvoie le nom de fichier de ce `AbstractPath` sans l'extension. |
| abstract [IsFile](../../aspose.gis/abstractpath/isfile/)() | Obtient une valeur indiquant si ce chemin pointe vers un fichier existant qui peut être ouvert en lecture. |
| abstract [ListDirectory](../../aspose.gis/abstractpath/listdirectory/)() | Renvoie les chemins situés à l'intérieur de ce `AbstractPath`, s'il s'agit d'un répertoire. |
| abstract [Open](../../aspose.gis/abstractpath/open/)(FileAccess) | Ouvre ce `AbstractPath` en tant que fichier. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Renvoie un nouveau `AbstractPath` avec l'extension de fichier modifiée à la valeur spécifiée. |

## Remarques

Un `AbstractPath` peut spécifier un emplacement sur un système de fichiers local, un emplacement sur un système de fichiers distant ou un stockage externe comme le stockage Azure Blob, etc. L'emplacement peut pointer vers des objets semblables à des fichiers existants ou non, des objets semblables à des répertoires, ou avoir toute autre signification raisonnable pour l'environnement auquel il appartient. Par exemple, un héritier de `AbstractPath` qui représente un emplacement sur le système de fichiers local peut pointer vers un fichier existant, un répertoire, ou vers un endroit du système de fichiers qui n'a pas encore été créé. Afin de rendre un nouveau stockage de type système de fichiers disponible pour `Aspose.GIS`, il faut hériter de cette classe et implémenter ses méthodes abstraites.

### Voir aussi

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


