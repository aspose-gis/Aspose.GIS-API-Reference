---
title: "DatabaseQueryDataSourceBuilder.GeometryField"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "DatabaseQueryDataSourceBuilder 메서드. 지오메트리를 추출할 필드 이름을 구성합니다."
type: docs
weight: 40
url: /ko/net/aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/
---
## DatabaseQueryDataSourceBuilder.GeometryField method

지오메트리가 추출될 필드의 이름을 구성합니다.

```csharp
public DatabaseQueryDataSourceBuilder GeometryField(string name)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 이름 | String | gemetry 필드의 이름. |

### 반환 값

[`DatabaseQueryDataSourceBuilder`](../)

## 비고

현재 지원되는 바이너리 형식은 데이터베이스 측에서 ST_AsBinary, ST_AsWKB, ST_AsEWKB 메서드를 사용합니다. 그리고 이미 srs id(srid)를 포함하는 Extended WKB가 아닌 메서드를 사용할 경우, srid 정보를 포함하는 추가 필드를 사용하고 [`SridField`](../sridfield/)를 통해 구성해야 합니다.

### 또 보기

* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


