---
title: "AbstractPath.Open"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode AbstractPath. Ouvre cet AbstractPath en tant que fichier"
type: docs
weight: 120
url: /fr/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

Ouvre ce `AbstractPath` en tant que fichier.

```csharp
public abstract Stream Open(FileAccess access)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| accès | FileAccess | Spécifie un sous-ensemble d'opérations pouvant être effectuées sur un Stream. |

### Valeur de retour

Un flux (Stream) ouvert avec le FileAccess spécifié.

## Remarques

Si *access* possède le drapeau Write activé, et que le fichier n'existe pas, un implémenteur doit le créer.  Un `AbstractPath` peut être ouvert plusieurs fois par `Aspose.GIS`. Cela est nécessaire afin de lire un fichier indépendamment avec plusieurs flux. Vous ne devez pas mettre en cache le résultat mais plutôt renvoyer un nouveau Stream à chaque appel de cette méthode.

### Voir aussi

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


