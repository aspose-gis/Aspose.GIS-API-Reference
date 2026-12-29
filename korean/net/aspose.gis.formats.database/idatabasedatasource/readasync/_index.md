---
title: "IDatabaseDataSource.ReadAsync"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "IDatabaseDataSource 메서드. 지리공간 데이터를 읽기 위한 메서드"
type: docs
weight: 10
url: /ko/net/aspose.gis.formats.database/idatabasedatasource/readasync/
---
## ReadAsync(DbConnection, IDictionary&lt;string, object&gt;) {#readasync}

지리공간 데이터를 읽기 위한 메서드.

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, 
    IDictionary<string, object> sqlParametrs = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 연결 | DbConnection | Connection 객체. |
| sqlParametrs | IDictionary`2 | SQL 매개변수 집합 |

### 반환 값

요청 시 추가적인 기하 변환을 수행하기 위해 ReadVectorWrapper로 래핑된 InMemoryLayer의 단일 인스턴스를 반환합니다.

## 비고

연결은 구성되어 있어야 하며 열려 있는 상태여야 합니다.

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)

---

## ReadAsync(DbConnection, DbTransaction, IDictionary&lt;string, object&gt;) {#readasync_1}

트랜잭션 내에서 지리공간 데이터를 읽기 위한 메서드.

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, DbTransaction transaction, 
    IDictionary<string, object> sqlParametrs = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 연결 | DbConnection | Connection 객체. |
| 트랜잭션 | DbTransaction | 현재 트랜잭션. |
| sqlParametrs | IDictionary`2 | SQL 매개변수 집합 |

### 반환 값

요청 시 추가적인 기하 변환을 수행하기 위해 ReadVectorWrapper로 래핑된 InMemoryLayer의 단일 인스턴스를 반환합니다.

## 비고

연결은 구성되어 있어야 하며 열려 있는 상태여야 합니다.

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)


