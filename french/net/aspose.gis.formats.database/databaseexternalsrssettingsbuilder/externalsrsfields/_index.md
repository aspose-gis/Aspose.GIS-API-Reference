---
title: "DatabaseExternalSrsSettingsBuilder.ExternalSrsFields"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode DatabaseExternalSrsSettingsBuilder. Spécifie les noms de champs spéciaux à partir desquels lire les informations sur les systèmes de référence spatiale demandés supplémentaires"
type: docs
weight: 20
url: /fr/net/aspose.gis.formats.database/databaseexternalsrssettingsbuilder/externalsrsfields/
---
## DatabaseExternalSrsSettingsBuilder.ExternalSrsFields method

Spécifie les noms de champs spéciaux à partir desquels lire les informations sur les systèmes de référence spatiale supplémentaires demandés.

```csharp
public DatabaseExternalSrsSettingsBuilder ExternalSrsFields(string authSridField, 
    string srTextField)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| authSridField | String | Champ pour lire l'identifiant du système de référence spatiale, par défaut : auth_srid. |
| srTextField | String | Champ pour lire le système de coordonnées spatiales représenté par le WKT, par défaut : srtext. |

### Valeur de retour

[`DatabaseExternalSrsSettingsBuilder`](../)

## Remarques

Pas besoin de le définir si vos champs portent les noms par défaut auth_srid et srtext.

### Voir aussi

* class [DatabaseExternalSrsSettingsBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databaseexternalsrssettingsbuilder/)
* assembly [Aspose.GIS](../../../)


