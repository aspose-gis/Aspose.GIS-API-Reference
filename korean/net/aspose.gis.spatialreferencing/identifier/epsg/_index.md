---
title: "Identifier.Epsg"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Identifier 메서드. epsgCode 코드를 가진 EPSG 식별자를 나타내는 새 Identifier를 생성합니다."
type: docs
weight: 20
url: /ko/net/aspose.gis.spatialreferencing/identifier/epsg/
---
## Identifier.Epsg method

코드 *epsgCode*를 가진 EPSG 식별자를 나타내는 새 Identifier를 생성합니다.

```csharp
public static Identifier Epsg(int epsgCode)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| epsgCode | Int32 | Epsg 코드. |

### 반환 값

[`AuthorityName`](../authorityname/) "EPSG"와 [`AuthorityUniqueIdentifier`](../authorityuniqueidentifier/)*epsgCode* 로 새 식별자를 생성합니다. *epsgCode* 가 0보다 작으면 `null`을 반환합니다;

### 또 보기

* class [Identifier](../)
* namespace [Aspose.Gis.SpatialReferencing](../../identifier/)
* assembly [Aspose.GIS](../../../)


