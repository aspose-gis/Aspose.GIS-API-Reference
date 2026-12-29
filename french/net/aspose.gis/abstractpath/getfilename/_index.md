---
title: "AbstractPath.GetFileName"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode AbstractPath. Retourne le nom de fichier et l'extension de cet AbstractPath"
type: docs
weight: 80
url: /fr/net/aspose.gis/abstractpath/getfilename/
---
## AbstractPath.GetFileName method

Retourne le nom de fichier et l'extension de ce [`AbstractPath`](../).

```csharp
public string GetFileName()
```

### Valeur de retour

Les caractères après le dernier caractère [`Separator`](../separator/) dans le [`Location`](../location/). Si le dernier caractère est le caractère [`Separator`](../separator/), une chaîne vide est renvoyée. S'il n'y a aucun caractère [`Separator`](../separator/) dans le [`Location`](../location/), le [`Location`](../location/) lui‑même est renvoyé.

## Exemples

Pour un `AbstractPath` dont le [`Location`](../location/) est égal à `"/directory/file.txt"` et le [`Separator`](../separator/) est égal à `'/'`, cette méthode renvoie `"file.txt"`.

### Voir aussi

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


