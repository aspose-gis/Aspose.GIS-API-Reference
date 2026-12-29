---
title: "IDatabaseDataSource.ReadAsync"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IDatabaseDataSource. Méthode de lecture des données géospatiales"
type: docs
weight: 10
url: /fr/net/aspose.gis.formats.database/idatabasedatasource/readasync/
---
## ReadAsync(DbConnection, IDictionary&lt;string, object&gt;) {#readasync}

Méthode pour lire des données géospatiales.

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, 
    IDictionary<string, object> sqlParametrs = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| connexion | DbConnection | Objet Connection. |
| sqlParametrs | IDictionary`2 | Ensemble de paramètres SQL |

### Valeur de retour

Renvoie une instance unique de InMemoryLayer enveloppée dans ReadVectorWrapper pour effectuer des transformations géométriques supplémentaires à la demande.

## Remarques

La connexion doit être configurée et être ouverte.

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)

---

## ReadAsync(DbConnection, DbTransaction, IDictionary&lt;string, object&gt;) {#readasync_1}

Méthode pour lire des données géospatiales dans le cadre d'une transaction..

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, DbTransaction transaction, 
    IDictionary<string, object> sqlParametrs = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| connexion | DbConnection | Objet Connection. |
| transaction | DbTransaction | Transaction en cours. |
| sqlParametrs | IDictionary`2 | Ensemble de paramètres SQL |

### Valeur de retour

Renvoie une instance unique de InMemoryLayer enveloppée dans ReadVectorWrapper pour effectuer des transformations géométriques supplémentaires à la demande.

## Remarques

La connexion doit être configurée et être ouverte.

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)


