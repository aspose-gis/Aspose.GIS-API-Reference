---
title: "AbstractPath.Combine"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "AbstractPath 메서드. 이 AbstractPath를 지정된 경로 구성 요소와 결합합니다."
type: docs
weight: 50
url: /ko/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

이 [`AbstractPath`](../)를 지정된 경로 구성 요소와 결합합니다.

```csharp
public virtual AbstractPath Combine(string location)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| location | String | 이 [`AbstractPath`](../)에 추가할 경로 구성 요소입니다. |

### 반환 값

이 [`AbstractPath`](../)와 인수의 위치를 결합한 [`Location`](../location/)을 가리키는 새로운 [`AbstractPath`](../)입니다.

## 비고

보통 이 메서드는 상속자에 의해 재정의되지 않아야 합니다. 기본 구현은 이 [`Location`](../location/)에 인수를 연결하고, 연결된 문자열을 인수로 하여 [`WithLocation`](../withlocation/) 메서드를 호출합니다. 결합 결과는 다음과 같이 정의됩니다: 인수가 [`Separator`](../separator/)로 시작하면 결합 결과는 인수와 동일합니다; 그렇지 않고, [`Location`](../location/)이 [`Separator`](../separator/)로 끝나면 결합 결과는 ` + `와 같습니다; 그렇지 않으면 결과는 ` + + `와 같습니다.

### 또 보기

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


