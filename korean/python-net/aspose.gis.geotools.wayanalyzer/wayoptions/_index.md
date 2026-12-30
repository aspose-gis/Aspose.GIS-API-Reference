---
title: "WayOptions 클래스"
type: docs
weight: 20
url: /ko/python-net/aspose.gis.geotools.wayanalyzer/wayoptions/
---

**Summary:** Options to find a way on the map

**Module:** [aspose.gis.geotools.wayanalyzer](/psd/python-net/aspose.gis.geotools.wayanalyzer/)

**Full Name:** aspose.gis.geotools.wayanalyzer.WayOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **설명** |
| :- | :- |
| [WayOptions(scale)](#WayOptions_scale_1) | 기본 옵션을 사용하여 인스턴스를 생성합니다. |
## **Properties**
| **Name** | **Type** | **Access** | **설명** |
| :- | :- | :- | :- |
| goal_point | [Point](/psd/python-net/aspose.gis.geometries/point/) | r/w | 경로의 Goal point |
| is_move_only_road | bool | r/w | 도로만으로 경로 찾기 |
| is_scale_fixed | bool | r | 스케일이 고정됨 |
| 반경 | double | r/w | 검색용 반경 |
| 스케일 | int | r/w | 지도 스케일 |
| start_point | [Point](/psd/python-net/aspose.gis.geometries/point/) | r/w | 경로의 시작점 |
## **Methods**
| **Name** | **설명** |
| :- | :- |
| [clone()](#clone__1) | 객체를 서로 복제합니다. |


### Constructor: WayOptions(scale) {#WayOptions_scale_1}


```
 WayOptions(scale) 
```

기본 옵션을 사용하여 인스턴스를 생성합니다.

**Parameters:**

| 매개변수 | 형식 | 설명 |
| :- | :- | :- |
| 스케일 | int | 스케일 상수 |

### Method: clone() {#clone__1}


```
 clone() 
```

객체를 서로 복제합니다.

**Returns**

| 형식 | 설명 |
| :- | :- |
| [WayOptions](/psd/python-net/aspose.gis.geotools.wayanalyzer/wayoptions) | 객체를 서로 복제 [WayOptions](/psd/python-net/aspose.gis.geotools.wayanalyzer/wayoptions/). |


