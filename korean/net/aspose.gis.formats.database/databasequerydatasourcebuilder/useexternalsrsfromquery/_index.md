---
title: "DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "DatabaseQueryDataSourceBuilder 메서드. Aspose.GIS 라이브러리에 사전 설치된 데이터를 우회하여 타사 공간 참조 시스템 데이터를 사용하도록 데이터 소스를 구성할 수 있게 합니다."
type: docs
weight: 60
url: /ko/net/aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/
---
## DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery method

Aspose.GIS 라이브러리에 사전 설치된 데이터를 우회하여 서드파티 공간 참조 시스템 데이터를 사용하도록 데이터 소스를 구성할 수 있습니다.

```csharp
public DatabaseExternalSrsSettingsBuilder UseExternalSrsFromQuery(string srsQuery)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| srsQuery | String | 피처를 검색하기 위한 메인 쿼리에서 사용되는 추가 공간 좌표 시스템에 대한 정보를 검색하는 쿼리. |

### 반환 값

[`DatabaseExternalSrsSettingsBuilder`](../../databaseexternalsrssettingsbuilder/)

## 비고

데이터베이스에서 미리 추출한 공간 참조 시스템 목록에 없지만 메인 쿼리에서 사용되는 경우, 라이브러리는 내장된 srs를 사용하려고 시도한다는 점을 알아두는 것이 중요합니다. 쿼리 예시: SELECT auth_srid, srtext FROM spatial_ref_sys WHERE srid = 4284

### 또 보기

* class [DatabaseExternalSrsSettingsBuilder](../../databaseexternalsrssettingsbuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


