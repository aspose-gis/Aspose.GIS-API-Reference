---
title: "NumericFormat.RoundTrip"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "NumericFormat 속성. 숫자 값을 문자열로 변환한 후 다시 같은 숫자 값으로 파싱될 수 있도록 변환하고 보장하려고 시도합니다."
type: docs
weight: 10
url: /ko/net/aspose.gis/numericformat/roundtrip/
---
## NumericFormat.RoundTrip property

숫자 값을 문자열로 변환한 후 동일한 숫자 값으로 다시 파싱될 수 있도록 변환하고 시도합니다.

```csharp
public static NumericFormat RoundTrip { get; }
```

## 비고

내부적으로 코드는 WKT용 숫자 문자열을 다음과 같이 생성합니다: coordinate.ToString("R", CultureInfo.InvariantCulture) 결정.

### 또 보기

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


