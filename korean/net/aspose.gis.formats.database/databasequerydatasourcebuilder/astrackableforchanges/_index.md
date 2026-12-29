---
title: "DatabaseQueryDataSourceBuilder.AsTrackableForChanges"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "DatabaseQueryDataSourceBuilder 메서드. 결과 레이어가 변경 사항을 추적하도록 구성하고, 변경된 내용을 동기화할 데이터 소스를 생성합니다."
type: docs
weight: 20
url: /ko/net/aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/
---
## DatabaseQueryDataSourceBuilder.AsTrackableForChanges method

결과 레이어를 구성하여 변경 사항을 추적하고, 만든 변경 사항을 동기화할 데이터 소스를 생성합니다.

```csharp
public DatabaseEditableDataSourceBuilder AsTrackableForChanges(string tableName, 
    string identityAttribute, bool overwriteSameKey = false, string dbFunc = "ST_GeomFromWKB")
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| tableName | String | 변경이 적용될 테이블의 이름. |
| identityAttribute | String | 피처를 고유하게 식별하는 데 사용되는 피처의 속성입니다. |
| overwriteSameKey | Boolean | 이 플래그가 true로 설정되면, 레이어에 이미 존재하는 고유 식별자와 동일한 식별자를 가진 새로 추가된 피처는 현재 피처가 덮어쓰여지고, 차이가 발견될 경우 데이터가 업데이트된 것으로 읽어집니다. |
| dbFunc | String | 현재 데이터베이스의 이진 데이터를 지리 데이터 표현으로 변환하기 위해 SQL 쿼리에서 제공될 함수. |

### 반환 값

[`DatabaseEditableDataSourceBuilder`](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)

### 또 보기

* class [DatabaseEditableDataSourceBuilder](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


