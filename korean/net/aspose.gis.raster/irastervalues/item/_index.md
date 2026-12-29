---
title: "IRasterValues.Item"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "IRasterValues 속성. 밴드 값을 double 형식으로 가져옵니다"
type: docs
weight: 10
url: /ko/net/aspose.gis.raster/irastervalues/item/
---
## IRasterValues indexer

`double` 타입으로 밴드 값을 가져옵니다.

```csharp
public double this[int bandIndex] { get; }
```

| 매개변수 | 설명 |
| --- | --- |
| bandIndex | 밴드의 인덱스입니다. 번호는 0부터 시작합니다. |

### 반환 값

변환된 값들입니다.

## 비고

밴드 유형이 RawBits인 경우 예외를 방지하기 위해 [`AsRawBits`](../asrawbits/) 메서드를 사용하는 것을 고려하십시오.

### 또 보기

* interface [IRasterValues](../)
* namespace [Aspose.Gis.Raster](../../irastervalues/)
* assembly [Aspose.GIS](../../../)


