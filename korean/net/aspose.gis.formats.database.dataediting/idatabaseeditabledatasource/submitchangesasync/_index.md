---
title: "IDatabaseEditableDataSource.SubmitChangesAsync"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "IDatabaseEditableDataSource 메서드. 데이터베이스에 누적된 변경 사항을 저장할 수 있습니다"
type: docs
weight: 10
url: /ko/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/
---
## IDatabaseEditableDataSource.SubmitChangesAsync method

데이터베이스에 누적된 변경 사항을 저장할 수 있습니다.

```csharp
public Task SubmitChangesAsync(VectorLayer layer, DbConnection connection, 
    DbTransaction transaction)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 레이어 | VectorLayer | 변경 사항을 추적할 수 있는 레이어. |
| 연결 | DbConnection | 데이터베이스에 대한 열린 연결. |
| 트랜잭션 | DbTransaction | 트랜잭션 |

### 반환 값

Task

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException |  |

## 비고

레이어에 변경 사항을 추적할 수 있는 기능이 없을 경우 InvalidOperationException 예외가 발생합니다. 연결이 열려 있지 않으면 InvalidOperationException 예외가 발생합니다.

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseEditableDataSource](../)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../idatabaseeditabledatasource/)
* assembly [Aspose.GIS](../../../)


