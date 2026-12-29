---
title: "Dataset.Open"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Dataset. Открывает набор данных"
type: docs
weight: 20
url: /ru/net/aspose.gis/dataset/open/
---
## Open(string, FileDriver) {#open_3}

Открывает набор данных.

```csharp
public static Dataset Open(string path, FileDriver driver)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к набору данных. |
| драйвер | FileDriver | Драйвер для использования. |

### Возвращаемое значение

Экземпляр [`Dataset`](../).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver) {#open}

Открывает набор данных.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к набору данных. |
| драйвер | FileDriver | Драйвер для использования. |

### Возвращаемое значение

Экземпляр [`Dataset`](../).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(string, FileDriver, DriverOptions) {#open_4}

Открывает набор данных.

```csharp
public static Dataset Open(string path, FileDriver driver, DriverOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к набору данных. |
| драйвер | FileDriver | Драйвер для использования. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`Dataset`](../).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver, DriverOptions) {#open_1}

Открывает набор данных.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к набору данных. |
| драйвер | FileDriver | Драйвер для использования. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`Dataset`](../).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(IDbConnection, DatabaseDriver) {#open_2}

Открывает набор данных.

```csharp
public static Dataset Open(IDbConnection connection, DatabaseDriver driver)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| соединение | IDbConnection | Открыто соединение с базой данных. |
| драйвер | DatabaseDriver | Драйвер для использования. |

### Возвращаемое значение

Экземпляр [`Dataset`](../).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [DatabaseDriver](../../databasedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


