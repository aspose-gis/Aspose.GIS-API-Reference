---
title: "Classe Metered"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Metered. Fournit des méthodes pour définir la clé mesurée"
type: docs
weight: 3420
url: /fr/net/aspose.gis/metered/
---
## Metered class

Fournit des méthodes pour définir la clé mesurée.

```csharp
public class Metered
```

## Méthodes

| Nom | Description |
| --- | --- |
| static [GetConsumptionCredit](../../aspose.gis/metered/getconsumptioncredit/)() | Obtient le crédit de consommation |
| static [GetConsumptionQuantity](../../aspose.gis/metered/getconsumptionquantity/)() | Obtient la taille du fichier de consommation |
| static [ResetMeteredKey](../../aspose.gis/metered/resetmeteredkey/)() | Supprime la licence précédemment configurée |
| static [SetMeteredKey](../../aspose.gis/metered/setmeteredkey/)(string, string) | Définit la clé publique et privée mesurée |

## Exemples

Dans cet exemple, une tentative sera faite pour définir la clé publique et privée mesurée

```csharp
[C#]

Metered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Metered.SetMeteredKey("PublicKey", "PrivateKey")
```

le fichier jar du composant:

```csharp
Metered.setMeteredKey("PublicKey", "PrivateKey");
```

### Voir aussi

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


