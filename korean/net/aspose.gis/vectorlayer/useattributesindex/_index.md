---
title: "VectorLayer.UseAttributesIndex"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "VectorLayer 메서드. WhereGreater와 같은 필터 메서드에서 속성 값으로 필터링을 빠르게 하기 위해 속성 인덱스를 로드합니다. 인덱스가 없으면 먼저 생성합니다. forceRebuild를 사용하여 인덱스를 강제로 재생성합니다."
type: docs
weight: 200
url: /ko/net/aspose.gis/vectorlayer/useattributesindex/
---
## UseAttributesIndex(string, string, bool) {#useattributesindex_1}

속성 값을 기반으로 하는 필터 메서드(예: [`WhereGreater`](../../featuressequence/wheregreater/))에서 필터링 속도를 높이기 위해 속성 인덱스를 로드합니다. 인덱스가 없으면 먼저 생성합니다. 인덱스 재생성을 강제하려면 *forceRebuild*를 사용하십시오.

```csharp
public void UseAttributesIndex(string indexPath, string attributeName, bool forceRebuild = false)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| indexPath | String | 인덱스 파일의 경로. |
| attributeName | String | 인덱스를 구축할 속성의 이름. |
| forceRebuild | Boolean | 인덱스가 이미 존재하더라도 재생성할지 여부. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | 해당 이름을 가진 속성이 레이어에 존재하지 않습니다. |
| IOException | I/O 오류가 발생했습니다. |
| InvalidOperationException | 지정된 속성에 대한 인덱스가 이미 이 레이어에 로드되었습니다. |
| [GisException](../../gisexception/) | 파일이 존재하지만 Aspose.GIS에서 생성한 속성 인덱스 파일이 아닙니다. |

### 또 보기

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseAttributesIndex(AbstractPath, string, bool) {#useattributesindex}

속성 값을 기반으로 하는 필터 메서드(예: [`WhereGreater`](../../featuressequence/wheregreater/))에서 필터링 속도를 높이기 위해 속성 인덱스를 로드합니다. 인덱스가 없으면 먼저 생성합니다. 인덱스 재생성을 강제하려면 *forceRebuild*를 사용하십시오.

```csharp
public virtual void UseAttributesIndex(AbstractPath indexPath, string attributeName, 
    bool forceRebuild = false)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| indexPath | AbstractPath | 인덱스 파일의 경로. |
| attributeName | String | 인덱스를 구축할 속성의 이름. |
| forceRebuild | Boolean | 인덱스가 이미 존재하더라도 재생성할지 여부. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | 해당 이름을 가진 속성이 레이어에 존재하지 않습니다. |
| IOException | I/O 오류가 발생했습니다. |
| InvalidOperationException | 지정된 속성에 대한 인덱스가 이미 이 레이어에 로드되었습니다. |
| [GisException](../../gisexception/) | 파일이 존재하지만 Aspose.GIS에서 생성한 속성 인덱스 파일이 아닙니다. |

### 또 보기

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


