---
title: "AbstractPath.GetFileName"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "AbstractPath 메서드. 이 AbstractPath의 파일 이름과 확장자를 반환합니다."
type: docs
weight: 80
url: /ko/net/aspose.gis/abstractpath/getfilename/
---
## AbstractPath.GetFileName method

이 [`AbstractPath`](../)의 파일 이름과 확장자를 반환합니다.

```csharp
public string GetFileName()
```

### 반환 값

[`Location`](../location/)에서 마지막 [`Separator`](../separator/) 문자 뒤의 문자들입니다. 마지막 문자가 [`Separator`](../separator/) 문자이면 빈 문자열이 반환됩니다. [`Location`](../location/)에 [`Separator`](../separator/) 문자가 없으면, [`Location`](../location/) 자체가 반환됩니다.

## 예제

[`Location`](../location/)이 \"/directory/file.txt\"이고 [`Separator`](../separator/)가 '/'인 `AbstractPath`에 대해, 이 메서드는 \"file.txt\"을 반환합니다.

### 또 보기

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


