---
title: "GeoConvert.ParsePointText"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "GeoConvert 메서드. 좌표를 포함하는 문자열을 IPoint 객체로 변환합니다."
type: docs
weight: 20
url: /ko/net/aspose.gis/geoconvert/parsepointtext/
---
## GeoConvert.ParsePointText method

좌표를 포함하는 문자열을 IPoint 객체로 변환합니다.

```csharp
public static IPoint ParsePointText(string text)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 텍스트 | String | 변환할 좌표를 포함하는 문자열입니다. 문자열에는 위도와 경도 좌표가 모두 포함되어야 합니다. 좌표는 공백, 쉼표 또는 세미콜론으로 구분되어야 합니다. |

### 반환 값

입력 문자열과 동등한 좌표를 가진 IPoint 객체.

### 예외

| 예외 | 조건 |
| --- | --- |
| [GisException](../../gisexception/) |  |

## 비고

예시: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### 또 보기

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


