---
title: "GeoConvert.TryParsePointText"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "GeoConvert 메서드. 좌표를 포함하는 문자열을 IPoint 객체로 변환합니다. 반환값은 변환이 성공했는지 실패했는지를 나타냅니다."
type: docs
weight: 30
url: /ko/net/aspose.gis/geoconvert/tryparsepointtext/
---
## GeoConvert.TryParsePointText method

좌표를 포함하는 문자열을 IPoint 객체로 변환합니다. 반환값은 변환이 성공했는지 여부를 나타냅니다.

```csharp
public static bool TryParsePointText(string text, out IPoint point)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 텍스트 | String | 변환할 좌표를 포함하는 문자열입니다. 문자열에는 위도와 경도 좌표가 모두 포함되어야 합니다. 좌표는 공백, 쉼표 또는 세미콜론으로 구분되어야 합니다. |
| 점 | IPoint& | 이 메서드가 반환될 때, 변환이 성공하면 파싱된 좌표를 가진 IPoint 객체를 포함하고, 변환이 실패하면 null을 반환합니다. |

### 반환 값

텍스트가 성공적으로 파싱되면 True, 그렇지 않으면 False.

## 비고

예시: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### 또 보기

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


