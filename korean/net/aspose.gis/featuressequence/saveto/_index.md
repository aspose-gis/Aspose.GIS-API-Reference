---
title: "FeaturesSequence.SaveTo"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FeaturesSequence 메서드. 피처 시퀀스를 레이어에 저장합니다"
type: docs
weight: 50
url: /ko/net/aspose.gis/featuressequence/saveto/
---
## SaveTo(string, FileDriver) {#saveto_2}

피처 시퀀스를 레이어에 저장합니다.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| destinationPath | String | 출력 레이어의 경로. |
| destinationDriver | FileDriver | 출력 레이어에 대한 포맷 드라이버. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 모든 인자는 `null`입니다. |
| [GisException](../../gisexception/) | 파일에서/파일로 피처를 읽거나 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | 소스 공간 참조 시스템에서 대상 공간 참조 시스템으로 피처 기하 변환에 실패했습니다. |

### 또 보기

* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver) {#saveto}

피처 시퀀스를 레이어에 저장합니다.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| destinationPath | AbstractPath | 출력 레이어의 경로. |
| destinationDriver | FileDriver | 출력 레이어에 대한 포맷 드라이버. |

### 예외

| 예외 | 조건 |
| --- | --- |
| [GisException](../../gisexception/) | 파일에서/파일로 피처를 읽거나 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | 소스 공간 참조 시스템에서 대상 공간 참조 시스템으로 피처 기하 변환에 실패했습니다. |

### 또 보기

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(string, FileDriver, SavingOptions) {#saveto_3}

피처 시퀀스를 레이어에 저장합니다.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver, SavingOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| destinationPath | String | 출력 레이어의 경로. |
| destinationDriver | FileDriver | 출력 레이어에 대한 포맷 드라이버. |
| 옵션 | SavingOptions | 저장 절차에 대한 옵션. |

### 예외

| 예외 | 조건 |
| --- | --- |
| [GisException](../../gisexception/) | 파일에서/파일로 피처를 읽거나 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | 소스 공간 참조 시스템에서 대상 공간 참조 시스템으로 피처 기하 변환에 실패했습니다. |
| NotSupportedException | *options*에 지정된 공간 참조 시스템은 *destinationDriver*에서 지원되지 않습니다. |

### 또 보기

* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver, SavingOptions) {#saveto_1}

피처 시퀀스를 레이어에 저장합니다.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver, 
    SavingOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| destinationPath | AbstractPath | 출력 레이어의 경로. |
| destinationDriver | FileDriver | 출력 레이어에 대한 포맷 드라이버. |
| 옵션 | SavingOptions | 저장 절차에 대한 옵션. |

### 예외

| 예외 | 조건 |
| --- | --- |
| [GisException](../../gisexception/) | 파일에서/파일로 피처를 읽거나 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | 소스 공간 참조 시스템에서 대상 공간 참조 시스템으로 피처 기하 변환에 실패했습니다. |
| NotSupportedException | *options*에 지정된 공간 참조 시스템은 *destinationDriver*에서 지원되지 않습니다. |

### 또 보기

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


