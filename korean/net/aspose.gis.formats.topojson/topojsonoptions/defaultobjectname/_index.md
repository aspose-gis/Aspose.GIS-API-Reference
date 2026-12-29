---
title: "TopoJsonOptions.DefaultObjectName"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "TopoJsonOptions 속성. 피처가 기본적으로 배치되는 객체의 이름"
type: docs
weight: 20
url: /ko/net/aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/
---
## TopoJsonOptions.DefaultObjectName property

기본적으로 피처가 배치되는 객체의 이름.

```csharp
public string DefaultObjectName { get; set; }
```

## 비고

이 옵션은 쓰기 옵션이며 - 읽기에 영향을 주지 않습니다. TopoJSON은任意의 수의 명명된 객체를 포함할 수 있습니다. 각 객체는 여러 개의 피처를 포함할 수 있습니다. 피처를 어느 객체에 배치할지 지정하려면 [`ObjectNameAttribute`](../objectnameattribute/) 속성을 사용하십시오. 이름이 [`ObjectNameAttribute`](../objectnameattribute/)인 속성이 `null`이거나 일부 피처에 설정되지 않은 경우, 해당 피처는 `DefaultObjectName`이라는 이름의 객체에 추가됩니다. 이름이 [`ObjectNameAttribute`](../objectnameattribute/)인 속성이 [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) 컬렉션에 존재하지 않으면, 모든 피처가 [`ObjectNameAttribute`](../objectnameattribute/)이라는 이름의 객체에 배치됩니다. 기본값은 \"unnamed\"입니다.

### 또 보기

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


