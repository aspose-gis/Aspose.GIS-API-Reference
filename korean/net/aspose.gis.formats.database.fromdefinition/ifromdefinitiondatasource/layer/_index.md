---
title: "IFromDefinitionDataSource.Layer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "IFromDefinitionDataSource 속성. 데이터베이스에 대해 LINQ 쿼리를 수행할 수 있는 IQueryable을 구현하는 객체를 반환하는 속성입니다."
type: docs
weight: 10
url: /ko/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/
---
## IFromDefinitionDataSource.Layer property

데이터베이스에 대해 LINQ 쿼리를 수행할 수 있는 IQueryable을 구현하는 객체를 반환하는 속성.

```csharp
public IQueryable<Feature> Layer { get; }
```

### 반환 값

IQueryable

## 비고

또한 쿼리는 ToArray() 또는 ToList()를 사용하여 동기식으로 표준 방식으로 실행하거나, 전체 레이어를 추출하는 비동기 방식인 [`ToVectorLayerAsync`](../../queryablelayerextension/tovectorlayerasync/)를 사용할 수 있습니다.

### 또 보기

* class [Feature](../../../aspose.gis/feature/)
* interface [IFromDefinitionDataSource](../)
* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../ifromdefinitiondatasource/)
* assembly [Aspose.GIS](../../../)


