---
title: "클래스 Identifier"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.SpatialReferencing.Identifier 클래스. 식별자는 객체에 대한 외부 설명에 대한 참조를 나타냅니다. WKT에서 SRS를 생성하면 Identifier는 AUTHORITY 키워드에 해당합니다."
type: docs
weight: 4610
url: /ko/net/aspose.gis.spatialreferencing/identifier/
---
## Identifier class

식별자는 객체에 대한 외부 설명에 대한 참조를 나타냅니다. WKT에서 SRS를 생성하면 `Identifier`는 "AUTHORITY" 키워드에 해당합니다.

```csharp
public class Identifier : IEquatable<Identifier>
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [Identifier](identifier/)(string, string) | 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [AuthorityName](../../aspose.gis.spatialreferencing/identifier/authorityname/) { get; } | 권한 이름으로, [`AuthorityUniqueIdentifier`](./authorityuniqueidentifier/)를 제공합니다. |
| [AuthorityUniqueIdentifier](../../aspose.gis.spatialreferencing/identifier/authorityuniqueidentifier/) { get; } | 객체를 [`AuthorityName`](./authorityname/) 내에서 나타내는 고유한 방법입니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [Epsg](../../aspose.gis.spatialreferencing/identifier/epsg/)(int) | 코드 *epsgCode*를 가진 EPSG 식별자를 나타내는 새 Identifier를 생성합니다. |
| [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals)(Identifier) | 현재 객체가 동일한 유형의 다른 객체와 같은지 여부를 나타냅니다. |
| override [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals_1)(object) | 지정된 객체가 현재 객체와 같은지 여부를 확인합니다. |
| [GetEpsgCode](../../aspose.gis.spatialreferencing/identifier/getepsgcode/)() | 이 객체가 유효한 EPSG 식별자를 나타내는 경우(예: 권한 이름이 "EPSG"이고 권한 고유 식별자가 정수인 경우) - 해당 값을 반환합니다. 그렇지 않으면 -1을 반환합니다. |
| override [GetHashCode](../../aspose.gis.spatialreferencing/identifier/gethashcode/)() | 기본 해시 함수로 사용됩니다. |
| [operator ==](../../aspose.gis.spatialreferencing/identifier/op_equality/) | 연산자 ==를 구현합니다. |
| [operator !=](../../aspose.gis.spatialreferencing/identifier/op_inequality/) | 연산자 !=를 구현합니다. |

## 예제

WGS 84 공간 참조 시스템은 EPSG 코드 4326을 가지고 있으므로 식별자를 포함할 수 있습니다:

```csharp
new  {  = "EPSG",  = 4326 };
```

WGS 84 타원체는 EPSG 코드 7030을 가지고 있으며, 식별자를 포함할 수 있습니다:

```csharp
new  {  = "EPSG",  = 7030 };
```

### 또 보기

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


