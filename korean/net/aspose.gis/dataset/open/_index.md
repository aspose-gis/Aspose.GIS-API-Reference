---
title: "Dataset.Open"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Dataset 메서드. 데이터셋을 엽니다."
type: docs
weight: 20
url: /ko/net/aspose.gis/dataset/open/
---
## Open(string, FileDriver) {#open_3}

데이터세트를 엽니다.

```csharp
public static Dataset Open(string path, FileDriver driver)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 데이터셋 경로. |
| 드라이버 | FileDriver | 사용할 드라이버. |

### 반환 값

다음의 인스턴스 [`Dataset`](../).

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 데이터 세트를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver) {#open}

데이터세트를 엽니다.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 데이터셋 경로. |
| 드라이버 | FileDriver | 사용할 드라이버. |

### 반환 값

다음의 인스턴스 [`Dataset`](../).

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 데이터 세트를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(string, FileDriver, DriverOptions) {#open_4}

데이터세트를 엽니다.

```csharp
public static Dataset Open(string path, FileDriver driver, DriverOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 데이터셋 경로. |
| 드라이버 | FileDriver | 사용할 드라이버. |
| 옵션 | DriverOptions | 드라이버별 옵션. |

### 반환 값

다음의 인스턴스 [`Dataset`](../).

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 데이터 세트를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver, DriverOptions) {#open_1}

데이터세트를 엽니다.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver, DriverOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 데이터셋 경로. |
| 드라이버 | FileDriver | 사용할 드라이버. |
| 옵션 | DriverOptions | 드라이버별 옵션. |

### 반환 값

다음의 인스턴스 [`Dataset`](../).

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 데이터 세트를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(IDbConnection, DatabaseDriver) {#open_2}

데이터세트를 엽니다.

```csharp
public static Dataset Open(IDbConnection connection, DatabaseDriver driver)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 연결 | IDbConnection | 데이터베이스에 대한 연결이 열렸습니다. |
| 드라이버 | DatabaseDriver | 사용할 드라이버. |

### 반환 값

다음의 인스턴스 [`Dataset`](../).

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 데이터 세트를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [DatabaseDriver](../../databasedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


