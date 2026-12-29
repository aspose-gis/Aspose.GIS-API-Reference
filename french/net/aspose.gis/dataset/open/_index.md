---
title: "Dataset.Open"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Dataset. Ouvre l'ensemble de données"
type: docs
weight: 20
url: /fr/net/aspose.gis/dataset/open/
---
## Open(string, FileDriver) {#open_3}

Ouvre l'ensemble de données.

```csharp
public static Dataset Open(string path, FileDriver driver)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le jeu de données. |
| pilote | FileDriver | Pilote à utiliser. |

### Valeur de retour

Une instance de [`Dataset`](../).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver) {#open}

Ouvre l'ensemble de données.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le jeu de données. |
| pilote | FileDriver | Pilote à utiliser. |

### Valeur de retour

Une instance de [`Dataset`](../).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(string, FileDriver, DriverOptions) {#open_4}

Ouvre l'ensemble de données.

```csharp
public static Dataset Open(string path, FileDriver driver, DriverOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le jeu de données. |
| pilote | FileDriver | Pilote à utiliser. |
| options | DriverOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`Dataset`](../).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver, DriverOptions) {#open_1}

Ouvre l'ensemble de données.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le jeu de données. |
| pilote | FileDriver | Pilote à utiliser. |
| options | DriverOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`Dataset`](../).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(IDbConnection, DatabaseDriver) {#open_2}

Ouvre l'ensemble de données.

```csharp
public static Dataset Open(IDbConnection connection, DatabaseDriver driver)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| connexion | IDbConnection | Connexion ouverte à la base de données. |
| pilote | DatabaseDriver | Pilote à utiliser. |

### Valeur de retour

Une instance de [`Dataset`](../).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [DatabaseDriver](../../databasedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


