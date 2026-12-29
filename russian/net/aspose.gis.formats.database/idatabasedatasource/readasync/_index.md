---
title: "IDatabaseDataSource.ReadAsync"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IDatabaseDataSource. Метод для чтения геопространственных данных"
type: docs
weight: 10
url: /ru/net/aspose.gis.formats.database/idatabasedatasource/readasync/
---
## ReadAsync(DbConnection, IDictionary&lt;string, object&gt;) {#readasync}

Метод для чтения геопространственных данных.

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, 
    IDictionary<string, object> sqlParametrs = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| соединение | DbConnection | Объект Connection. |
| sqlParametrs | IDictionary`2 | Набор SQL параметров |

### Возвращаемое значение

Возвращает единственный экземпляр InMemoryLayer, обёрнутый в ReadVectorWrapper, для выполнения дополнительных геометрических преобразований по запросу.

## Примечания

Подключение должно быть сконфигурировано и находиться в открытом состоянии.

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)

---

## ReadAsync(DbConnection, DbTransaction, IDictionary&lt;string, object&gt;) {#readasync_1}

Метод для чтения геопространственных данных в рамках транзакции..

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, DbTransaction transaction, 
    IDictionary<string, object> sqlParametrs = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| соединение | DbConnection | Объект Connection. |
| транзакция | DbTransaction | Текущая транзакция. |
| sqlParametrs | IDictionary`2 | Набор SQL параметров |

### Возвращаемое значение

Возвращает единственный экземпляр InMemoryLayer, обёрнутый в ReadVectorWrapper, для выполнения дополнительных геометрических преобразований по запросу.

## Примечания

Подключение должно быть сконфигурировано и находиться в открытом состоянии.

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)


