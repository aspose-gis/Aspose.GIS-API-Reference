---
title: "AbstractPath.Combine"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode AbstractPath. Combine cet AbstractPath avec les composants de chemin spécifiés."
type: docs
weight: 50
url: /fr/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

Combine ce [`AbstractPath`](../) avec les composants de chemin spécifiés.

```csharp
public virtual AbstractPath Combine(string location)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| location | String | Un composant de chemin à ajouter à ce [`AbstractPath`](../). |

### Valeur de retour

Un nouveau [`AbstractPath`](../) pointant vers un [`Location`](../location/) qui est une combinaison des emplacements de ce [`AbstractPath`](../) et de l'argument.

## Remarques

Habituellement, cette méthode ne doit pas être remplacée par un héritier. L'implémentation par défaut concatène ce [`Location`](../location/) avec l'argument et appelle la méthode [`WithLocation`](../withlocation/) avec la chaîne concaténée comme argument. Le résultat de la combinaison est défini de la manière suivante : Si l'argument commence par le [`Separator`](../separator/), le résultat de la combinaison est égal à l'argument ; Sinon, si le [`Location`](../location/) se termine par le [`Separator`](../separator/), le résultat de la combinaison est égal à ` + ` ; Sinon, le résultat est égal à ` + + `

### Voir aussi

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


