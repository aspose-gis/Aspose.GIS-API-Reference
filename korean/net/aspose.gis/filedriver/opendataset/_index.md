---
title: "FileDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FileDriver 메서드. 데이터 세트를 엽니다"
type: docs
weight: 80
url: /ko/net/aspose.gis/filedriver/opendataset/
---
## OpenDataset(string) {#opendataset_2}

데이터세트를 엽니다.

```csharp
public Dataset OpenDataset(string path)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 데이터셋 경로. |

### 반환 값

[`Dataset`](../../dataset/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 데이터 세트를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 데이터셋을 열 수 없습니다 ([`CanOpenDatasets`](../canopendatasets/) 참조). |

### 또 보기

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath) {#opendataset}

데이터세트를 엽니다.

```csharp
public Dataset OpenDataset(AbstractPath path)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 데이터셋 경로. |

### 반환 값

[`Dataset`](../../dataset/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 데이터 세트를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 데이터셋을 열 수 없습니다 ([`CanOpenDatasets`](../canopendatasets/) 참조). |

### 또 보기

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(string, DriverOptions) {#opendataset_3}

데이터세트를 엽니다.

```csharp
public Dataset OpenDataset(string path, DriverOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 데이터셋 경로. |
| 옵션 | DriverOptions | 드라이버별 옵션. |

### 반환 값

[`Dataset`](../../dataset/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 데이터 세트를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 데이터셋을 열 수 없습니다 ([`CanOpenDatasets`](../canopendatasets/) 참조). |

### 또 보기

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

데이터세트를 엽니다.

```csharp
public virtual Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 데이터셋 경로. |
| 옵션 | DriverOptions | 드라이버별 옵션. |

### 반환 값

[`Dataset`](../../dataset/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 데이터 세트를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 데이터셋을 열 수 없습니다 ([`CanOpenDatasets`](../canopendatasets/) 참조). |

### 또 보기

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


