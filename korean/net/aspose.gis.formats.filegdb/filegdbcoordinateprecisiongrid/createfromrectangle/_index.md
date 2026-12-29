---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FileGdbCoordinatePrecisionGrid 메서드. 사각형 내부의 모든 값이 표현 가능하도록 새로운 FileGdbCoordinatePrecisionGrid를 생성합니다"
type: docs
weight: 20
url: /ko/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

`FileGdbCoordinatePrecisionGrid` 를 새로 생성하여 사각형 내의 모든 값이 표현될 수 있도록 합니다.

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| p1 | IPoint | 사각형의 한 모서리. |
| p2 | IPoint | 사각형의 반대 모서리. *p1*와 동일한 차원을 가져야 합니다. |

### 반환 값

`FileGdbCoordinatePrecisionGrid`는 사각형 내부의 모든 값이 표현 가능하도록 합니다. 사각형 밖의 값은 표현할 수 없으므로 FileGDB 레이어에 기록될 모든 좌표는 사각형 내부에 있어야 합니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | *p1*와 *p2*는 유효한 비어 있지 않은 사각형을 형성하지 않습니다: *p1* 또는 *p2*가 비어 있습니다. *p1*의 'HasZ' 플래그가 *p2*의 'HasZ' 플래그와 같지 않습니다. *p1*의 'HasM' 플래그가 *p2*의 'HasM' 플래그와 같지 않습니다. *p1*의 'X' 좌표가 *p2*의 'X' 좌표와 같습니다. *p1*의 'Y' 좌표가 *p2*의 'Y' 좌표와 같습니다. *p1*의 'Z' 좌표가 *p2*의 'Z' 좌표와 같습니다. *p1*의 'M' 좌표가 *p2*의 'M' 좌표와 같습니다. 모든 좌표가 NaN이거나 무한대입니다. |

### 또 보기

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


