---
title: "DatabaseDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "DatabaseDriver 메서드. 데이터셋을 엽니다."
type: docs
weight: 10
url: /ko/net/aspose.gis/databasedriver/opendataset/
---
## DatabaseDriver.OpenDataset method

데이터세트를 엽니다.

```csharp
public abstract Dataset OpenDataset(IDbConnection connection)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 연결 | IDbConnection | 데이터베이스에 대한 연결이 열렸습니다. |

### 반환 값

[`Dataset`](../../dataset/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 연결이 `null`입니다. |
| [GisException](../../gisexception/) | 데이터 세트를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [Dataset](../../dataset/)
* class [DatabaseDriver](../)
* namespace [Aspose.Gis](../../databasedriver/)
* assembly [Aspose.GIS](../../../)


