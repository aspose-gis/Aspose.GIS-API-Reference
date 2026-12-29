---
title: "FileDriver.EditLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode FileDriver. Ouvre une couche pour la modification."
type: docs
weight: 70
url: /fr/net/aspose.gis/filedriver/editlayer/
---
## EditLayer(string, DriverOptions) {#editlayer_1}

Ouvre une couche pour la modification.

```csharp
public VectorLayer EditLayer(string path, DriverOptions options = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |
| options | DriverOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`VectorLayer`](../../vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'entité depuis le fichier. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, DriverOptions) {#editlayer}

Ouvre une couche pour la modification.

```csharp
public virtual VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| options | DriverOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`VectorLayer`](../../vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'entité depuis le fichier. |
| NotSupportedException | Le pilote ne peut pas modifier les couches. |
| IOException | Une erreur d’E/S s’est produite. |

## Remarques

Le pilote crée une couche interne contenant toutes les entités. Mais nous avons la possibilité d'utiliser l'espace disque plutôt que la RAM. Il existe des pilotes pour une utilisation plus optimale des ressources (voir la documentation spécifique du pilote). De plus, le pilote peut modifier une couche s'il peut créer et ouvrir les couches.

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


