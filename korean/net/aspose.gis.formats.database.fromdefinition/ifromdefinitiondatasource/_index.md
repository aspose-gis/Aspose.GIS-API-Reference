---
title: "인터페이스 IFromDefinitionDataSource"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Formats.Database.FromDefinition.IFromDefinitionDataSource 인터페이스. LINQ를 통해 데이터베이스에서 지리공간 데이터를 읽고 업데이트할 수 있는 기능을 제공합니다"
type: docs
weight: 1770
url: /ko/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/
---
## IFromDefinitionDataSource interface

LINQ를 통해 데이터베이스에서 지리공간 데이터를 읽고 업데이트하는 기능을 제공합니다.

```csharp
public interface IFromDefinitionDataSource
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [Layer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/) { get; } | 데이터베이스에 대해 LINQ 쿼리를 수행할 수 있는 IQueryable을 구현하는 객체를 반환하는 속성. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [GetEmptyLayer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/getemptylayer/)() | 빈 레이어를 생성할 수 있습니다. 이는 데이터베이스에 새 레코드를 추가할 때 유용할 수 있습니다. 하지만 이후에 해당 레이어를 사용하여 새로 추가된 레코드를 편집할 수 있습니다. |
| [SubmitChangesAsync](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/submitchangesasync/)() | 마지막으로 추출된 레이어에 누적된 변경 사항을 저장할 수 있습니다. |
| [UseConnection](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/useconnection/)(DbConnection) | 필수 구성, 현재 연결. |
| [UseTransaction](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/usetransaction/)(DbTransaction) | 필수 설정은 아니지만, 트랜잭션 내에서 일련의 작업을 수행해야 할 경우에 필요합니다. |

### 또 보기

* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../aspose.gis.formats.database.fromdefinition/)
* assembly [Aspose.GIS](../../)


