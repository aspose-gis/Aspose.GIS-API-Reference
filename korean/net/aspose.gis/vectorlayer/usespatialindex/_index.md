---
title: "VectorLayer.UseSpatialIndex"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "VectorLayer 메서드. WhereIntersects 및 NearestTo와 같은 필터 메서드에서 속성 값으로 필터링을 빠르게 하기 위해 공간 인덱스를 로드합니다. 인덱스가 없으면 먼저 생성합니다. forceRebuild를 사용하여 인덱스 재생성을 강제합니다."
type: docs
weight: 210
url: /ko/net/aspose.gis/vectorlayer/usespatialindex/
---
## UseSpatialIndex(string, bool) {#usespatialindex_1}

[`WhereIntersects`](../../featuressequence/whereintersects/) 및 [`NearestTo`](../nearestto/)와 같은 필터 메서드에서 속성 값으로 필터링을 빠르게 하기 위해 공간 인덱스를 로드합니다. 인덱스가 없으면 먼저 생성합니다. *forceRebuild*를 사용하여 인덱스 재생성을 강제합니다.

```csharp
public void UseSpatialIndex(string indexPath, bool forceRebuild = false)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| indexPath | String | 인덱스 파일의 경로. |
| forceRebuild | Boolean | 인덱스가 이미 존재하더라도 재생성할지 여부. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| IOException | I/O 오류가 발생했습니다. |
| InvalidOperationException | 이 레이어에 대한 공간 인덱스가 이미 로드되었습니다. |
| [GisException](../../gisexception/) | 파일이 존재하지만 Aspose.GIS에서 만든 공간 인덱스 파일이 아닙니다. |

### 또 보기

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseSpatialIndex(AbstractPath, bool) {#usespatialindex}

[`WhereIntersects`](../../featuressequence/whereintersects/) 및 [`NearestTo`](../nearestto/)와 같은 필터 메서드에서 속성 값으로 필터링을 빠르게 하기 위해 공간 인덱스를 로드합니다. 인덱스가 없으면 먼저 생성합니다. *forceRebuild*를 사용하여 인덱스 재생성을 강제합니다.

```csharp
public virtual void UseSpatialIndex(AbstractPath indexPath, bool forceRebuild = false)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| indexPath | AbstractPath | 인덱스 파일의 경로. |
| forceRebuild | Boolean | 인덱스가 이미 존재하더라도 재생성할지 여부. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| IOException | I/O 오류가 발생했습니다. |
| InvalidOperationException | 이 레이어에 대한 공간 인덱스가 이미 로드되었습니다. |
| [GisException](../../gisexception/) | 파일이 존재하지만 Aspose.GIS에서 만든 공간 인덱스 파일이 아닙니다. |

### 또 보기

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


