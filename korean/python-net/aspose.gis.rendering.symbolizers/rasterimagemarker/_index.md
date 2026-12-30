---
title: "RasterImageMarker 클래스"
type: docs
weight: 80
url: /ko/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/
---

**Summary:** This symbolizer renders a provided raster image.

**Module:** [aspose.gis.rendering.symbolizers](/psd/python-net/aspose.gis.rendering.symbolizers/)

**Full Name:** aspose.gis.rendering.symbolizers.RasterImageMarker

**Inheritance:** VectorSymbolizer

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **설명** |
| :- | :- |
| [RasterImageMarker(image_path)](#RasterImageMarker_image_path_1) | [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/) 클래스의 새 인스턴스를 초기화합니다. |
| [RasterImageMarker(image_path)](#RasterImageMarker_image_path_2) | [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/) 클래스의 새 인스턴스를 초기화합니다. |
| [RasterImageMarker(other)](#RasterImageMarker_other_3) | [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/) 클래스의 새 인스턴스를 초기화합니다. |
## **Properties**
| **Name** | **Type** | **Access** | **설명** |
| :- | :- | :- | :- |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | 마커의 높이를 지정합니다. |
| horizontal_anchor_point | [HorizontalAnchor](/psd/python-net/aspose.gis.rendering.symbolizers/horizontalanchor) | r/w | 마커 형태의 어느 쪽이 포인트 위치와 수평으로 정렬될지를 지정합니다. |
| horizontal_offset | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | 포인트 위치에서 형태 앵커 포인트까지의 수평 오프셋을 지정합니다. |
| null [static] | [NullVectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/nullvectorsymbolizer) | r | [NullVectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/nullvectorsymbolizer/)은 아무 것도 그리지 않으며 적용된 지오메트리의 렌더링을 효과적으로 건너뜁니다. |
| opacity | double | r/w | 레이어의 불투명도입니다. 기본값은 1.0입니다. |
| 회전 | double | r/w | 기호를 중심점 주위로 회전시키는 각도를 십진도 단위로 지정합니다.<br/>            양수 값은 시계 방향 회전을 나타내고, 음수 값은 반시계 방향 회전을 나타냅니다. |
| vertical_anchor_point | [VerticalAnchor](/psd/python-net/aspose.gis.rendering.symbolizers/verticalanchor) | r/w | 마커 형태의 어느 쪽이 포인트 위치와 수직으로 정렬될지를 지정합니다. |
| vertical_offset | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | 포인트 위치에서 형태 앵커 포인트까지의 수직 오프셋을 지정합니다. |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | 마커의 너비를 지정합니다. |
## **Methods**
| **Name** | **설명** |
| :- | :- |
| [clone()](#clone__1) | 이 인스턴스를 복제합니다. |


### Constructor: RasterImageMarker(image_path) {#RasterImageMarker_image_path_1}


```
 RasterImageMarker(image_path) 
```

[RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/) 클래스의 새 인스턴스를 초기화합니다.

**Parameters:**

| 매개변수 | 형식 | 설명 |
| :- | :- | :- |
| image_path | string | 파일 경로. |

### Constructor: RasterImageMarker(image_path) {#RasterImageMarker_image_path_2}


```
 RasterImageMarker(image_path) 
```

[RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/) 클래스의 새 인스턴스를 초기화합니다.

**Parameters:**

| 매개변수 | 형식 | 설명 |
| :- | :- | :- |
| image_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | 파일 경로. |

### Constructor: RasterImageMarker(other) {#RasterImageMarker_other_3}


```
 RasterImageMarker(other) 
```

[RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/) 클래스의 새 인스턴스를 초기화합니다.

**Parameters:**

| 매개변수 | 형식 | 설명 |
| :- | :- | :- |
| other | [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker) | 복사할 다른 [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/). |

### Method: clone() {#clone__1}


```
 clone() 
```

이 인스턴스를 복제합니다.

**Returns**

| 형식 | 설명 |
| :- | :- |
| [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker) | 이 인스턴스의 복제본입니다. |


