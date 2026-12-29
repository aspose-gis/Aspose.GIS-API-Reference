---
title: "AbstractPath.Open"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "AbstractPath 메서드. 이 AbstractPath를 파일로 엽니다."
type: docs
weight: 120
url: /ko/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

이 `AbstractPath`를 파일로 엽니다.

```csharp
public abstract Stream Open(FileAccess access)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 액세스 | FileAccess | 스트림에서 수행할 수 있는 작업의 하위 집합을 지정합니다. |

### 반환 값

지정된 FileAccess로 열린 스트림입니다.

## 비고

*access*에 Write 플래그가 설정되어 있고 파일이 존재하지 않을 경우, 상속자는 파일을 생성해야 합니다. `AbstractPath`는 `Aspose.GIS`에 의해 여러 번 열릴 수 있습니다. 이는 여러 스트림으로 파일을 독립적으로 읽기 위해 필요합니다. 결과를 캐시하지 말고 이 메서드가 호출될 때마다 새로운 스트림을 반환해야 합니다.

### 또 보기

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


