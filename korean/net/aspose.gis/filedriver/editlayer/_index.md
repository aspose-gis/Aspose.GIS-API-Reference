---
title: "FileDriver.EditLayer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FileDriver 메서드. 레이어를 편집하기 위해 엽니다."
type: docs
weight: 70
url: /ko/net/aspose.gis/filedriver/editlayer/
---
## EditLayer(string, DriverOptions) {#editlayer_1}

레이어를 편집을 위해 엽니다.

```csharp
public VectorLayer EditLayer(string path, DriverOptions options = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |
| 옵션 | DriverOptions | 드라이버별 옵션. |

### 반환 값

[`VectorLayer`](../../vectorlayer/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 파일에서 피처를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, DriverOptions) {#editlayer}

레이어를 편집을 위해 엽니다.

```csharp
public virtual VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |
| 옵션 | DriverOptions | 드라이버별 옵션. |

### 반환 값

[`VectorLayer`](../../vectorlayer/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 파일에서 피처를 읽는 중 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 레이어를 편집할 수 없습니다. |
| IOException | I/O 오류가 발생했습니다. |

## 비고

드라이버는 모든 피처를 포함하는 내부 레이어를 생성합니다. 하지만 RAM 대신 디스크 공간을 사용할 수 있는 옵션이 있습니다. 자원을 보다 효율적으로 사용할 수 있는 드라이버가 존재합니다 (특정 드라이버 문서를 참조). 또한 드라이버는 레이어를 생성하고 열 수 있다면 레이어를 편집할 수도 있습니다.

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


