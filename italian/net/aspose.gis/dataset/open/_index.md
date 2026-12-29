---
title: "Dataset.Open"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Dataset. Apre il dataset"
type: docs
weight: 20
url: /it/net/aspose.gis/dataset/open/
---
## Open(string, FileDriver) {#open_3}

Apre il dataset.

```csharp
public static Dataset Open(string path, FileDriver driver)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del dataset. |
| driver | FileDriver | Driver da utilizzare. |

### Valore di ritorno

Un'istanza di [`Dataset`](../).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver) {#open}

Apre il dataset.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del dataset. |
| driver | FileDriver | Driver da utilizzare. |

### Valore di ritorno

Un'istanza di [`Dataset`](../).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(string, FileDriver, DriverOptions) {#open_4}

Apre il dataset.

```csharp
public static Dataset Open(string path, FileDriver driver, DriverOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del dataset. |
| driver | FileDriver | Driver da utilizzare. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`Dataset`](../).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver, DriverOptions) {#open_1}

Apre il dataset.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del dataset. |
| driver | FileDriver | Driver da utilizzare. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`Dataset`](../).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(IDbConnection, DatabaseDriver) {#open_2}

Apre il dataset.

```csharp
public static Dataset Open(IDbConnection connection, DatabaseDriver driver)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| connessione | IDbConnection | Connessione aperta al database. |
| driver | DatabaseDriver | Driver da utilizzare. |

### Valore di ritorno

Un'istanza di [`Dataset`](../).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [DatabaseDriver](../../databasedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


