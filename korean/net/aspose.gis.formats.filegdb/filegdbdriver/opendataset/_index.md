---
title: "FileGdbDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FileGdbDriver 메서드. 데이터 세트를 엽니다"
type: docs
weight: 80
url: /ko/net/aspose.gis.formats.filegdb/filegdbdriver/opendataset/
---
## OpenDataset(string, FileGdbOptions) {#opendataset_5}

데이터세트를 엽니다.

```csharp
public Dataset OpenDataset(string path, FileGdbOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 데이터셋 경로. |
| 옵션 | FileGdbOptions | 드라이버별 옵션. |

### 반환 값

[`Dataset`](../../../aspose.gis/dataset/)의 인스턴스입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../../aspose.gis/gisexception/) | 데이터 세트에서 레이어를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 데이터셋을 열 수 없습니다 ([`CanOpenDatasets`](../canopendatasets/) 참조). |

### 또 보기

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

데이터세트를 엽니다.

```csharp
public override Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 데이터셋 경로. |
| 옵션 | DriverOptions | 드라이버별 옵션. |

### 반환 값

[`Dataset`](../../../aspose.gis/dataset/)의 인스턴스입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../../aspose.gis/gisexception/) | 데이터 세트에서 레이어를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 데이터셋을 열 수 없습니다 ([`CanOpenDatasets`](../canopendatasets/) 참조). |

### 또 보기

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, FileGdbOptions) {#opendataset_2}

데이터세트를 엽니다.

```csharp
public Dataset OpenDataset(AbstractPath path, FileGdbOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 데이터셋 경로. |
| 옵션 | FileGdbOptions | 드라이버별 옵션. |

### 반환 값

[`Dataset`](../../../aspose.gis/dataset/)의 인스턴스입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../../aspose.gis/gisexception/) | 데이터 세트에서 레이어를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 데이터셋을 열 수 없습니다 ([`CanOpenDatasets`](../canopendatasets/) 참조). |

### 또 보기

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


