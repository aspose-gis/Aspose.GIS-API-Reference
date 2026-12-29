---
title: "FileGdbDriver.CreateDataset"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FileGdbDriver 메서드. 데이터셋을 생성합니다."
type: docs
weight: 50
url: /ko/net/aspose.gis.formats.filegdb/filegdbdriver/createdataset/
---
## CreateDataset(string, FileGdbOptions) {#createdataset_5}

데이터세트를 생성합니다.

```csharp
public Dataset CreateDataset(string path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | 데이터 세트를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버는 데이터셋을 열 수 없습니다 ([`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/) 참조). |
| InvalidOperationException | 데이터셋이 이미 존재합니다. |

### 또 보기

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

데이터세트를 생성합니다.

```csharp
public override Dataset CreateDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | 데이터 세트를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버는 데이터셋을 열 수 없습니다 ([`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/) 참조). |
| InvalidOperationException | 데이터셋이 이미 존재합니다. |

### 또 보기

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, FileGdbOptions) {#createdataset_2}

데이터세트를 생성합니다.

```csharp
public Dataset CreateDataset(AbstractPath path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | 데이터 세트를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버는 데이터셋을 열 수 없습니다 ([`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/) 참조). |
| InvalidOperationException | 데이터셋이 이미 존재합니다. |

### 또 보기

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


