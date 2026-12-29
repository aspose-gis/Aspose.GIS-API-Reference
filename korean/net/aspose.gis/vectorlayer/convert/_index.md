---
title: "VectorLayer.Convert"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "VectorLayer 메서드. 레이어를 다른 형식으로 변환합니다."
type: docs
weight: 220
url: /ko/net/aspose.gis/vectorlayer/convert/
---
## Convert(string, FileDriver, string, FileDriver) {#convert_2}

레이어를 다른 형식으로 변환합니다.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| sourcePath | String | 변환될 레이어의 경로. |
| sourceDriver | FileDriver | 소스 레이어에 대한 포맷 드라이버. |
| destinationPath | String | 변환 결과로 생성될 레이어의 경로. |
| destinationDriver | FileDriver | 대상 레이어에 대한 포맷 드라이버. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로 중 하나가 `null` 입니다. |

### 또 보기

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver) {#convert}

레이어를 다른 형식으로 변환합니다.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| sourcePath | AbstractPath | 변환될 레이어의 경로. |
| sourceDriver | FileDriver | 소스 레이어에 대한 포맷 드라이버. |
| destinationPath | AbstractPath | 변환 결과로 생성될 레이어의 경로. |
| destinationDriver | FileDriver | 대상 레이어에 대한 포맷 드라이버. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로 중 하나가 `null` 입니다. |

### 또 보기

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(string, FileDriver, string, FileDriver, ConversionOptions) {#convert_3}

레이어를 다른 형식으로 변환합니다.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver, ConversionOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| sourcePath | String | 변환될 레이어의 경로. |
| sourceDriver | FileDriver | 소스 레이어에 대한 포맷 드라이버. |
| destinationPath | String | 변환 결과로 생성될 레이어의 경로. |
| destinationDriver | FileDriver | 대상 레이어에 대한 포맷 드라이버. |
| 옵션 | ConversionOptions | 변환 절차에 대한 옵션. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로 중 하나가 `null` 입니다. |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| [GisException](../../gisexception/) | 파일에서/파일로 피처를 읽거나 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | *options*에 지정된 공간 참조 시스템은 *destinationDriver*에서 지원되지 않습니다. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | 소스 공간 참조 시스템에서 대상 공간 참조 시스템으로 피처 기하 변환에 실패했습니다. |

### 또 보기

* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) {#convert_1}

레이어를 다른 형식으로 변환합니다.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver, ConversionOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| sourcePath | AbstractPath | 변환될 레이어의 경로. |
| sourceDriver | FileDriver | 소스 레이어에 대한 포맷 드라이버. |
| destinationPath | AbstractPath | 변환 결과로 생성될 레이어의 경로. |
| destinationDriver | FileDriver | 대상 레이어에 대한 포맷 드라이버. |
| 옵션 | ConversionOptions | 변환 절차에 대한 옵션. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로 중 하나가 `null` 입니다. |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| [GisException](../../gisexception/) | 파일에서/파일로 피처를 읽거나 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | *options*에 지정된 공간 참조 시스템은 *destinationDriver*에서 지원되지 않습니다. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | 소스 공간 참조 시스템에서 대상 공간 참조 시스템으로 피처 기하 변환에 실패했습니다. |

### 또 보기

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


