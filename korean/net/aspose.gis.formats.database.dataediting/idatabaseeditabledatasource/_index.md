---
title: "인터페이스 IDatabaseEditableDataSource"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Formats.Database.DataEditing.IDatabaseEditableDataSource 인터페이스. 이 인터페이스를 구현하는 객체는 레이어를 받아 변경 사항을 추적하고 데이터베이스에 저장할 수 있는 기능을 가집니다."
type: docs
weight: 1720
url: /ko/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/
---
## IDatabaseEditableDataSource interface

이 인터페이스를 구현하는 객체는 레이어를 받아들여 변경 사항을 추적하고 이를 데이터베이스에 저장할 수 있는 기능을 가지고 있습니다.

```csharp
public interface IDatabaseEditableDataSource : IDatabaseDataSource
```

## 메서드

| 이름 | 설명 |
| --- | --- |
| [SubmitChangesAsync](../../aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/)(VectorLayer, DbConnection, DbTransaction) | 데이터베이스에 누적된 변경 사항을 저장할 수 있습니다. |

## 비고

추적 가능한 레이어를 얻으려면 데이터 소스를 구성할 때 [`AsTrackableForChanges`](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/)를 호출하고, 이후 [`ReadAsync`](../../aspose.gis.formats.database/idatabasedatasource/readasync/)를 통해 레이어를 가져와야 합니다.

### 또 보기

* interface [IDatabaseDataSource](../../aspose.gis.formats.database/idatabasedatasource/)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../aspose.gis.formats.database.dataediting/)
* assembly [Aspose.GIS](../../)


