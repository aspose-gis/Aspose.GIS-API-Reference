---
title: "MultiStreamPath 클래스"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.MultiStreamPath 클래스. 이 클래스는 여러 파일을 포함하는 형식과 함께 작동합니다."
type: docs
weight: 3430
url: /ko/net/aspose.gis/multistreampath/
---
## MultiStreamPath class

이 클래스는 여러 파일을 포함하는 형식과 함께 작동합니다.

```csharp
public class MultiStreamPath : AbstractPath, IDisposable
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [MultiStreamPath](multistreampath/)(string, Dictionary&lt;string, Stream&gt;) | `MultiStreamPath`의 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| override [Location](../../aspose.gis/multistreampath/location/) { get; } | `AbstractPath`의 위치에 대한 문자열 표현을 가져옵니다. |
| override [Separator](../../aspose.gis/multistreampath/separator/) { get; } | 디렉터리 수준을 구분하는 구분 문자를 [`Location`](./location/) 문자열에서 가져옵니다. |
| [StreamSet](../../aspose.gis/multistreampath/streamset/) { get; } | 파일 이름에 매핑된 실제 스트림 집합입니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | 이 [`AbstractPath`](../abstractpath/)를 지정된 경로 구성 요소와 결합합니다. |
| override [Delete](../../aspose.gis/multistreampath/delete/)() | 이 경로가 가리키는 파일을 삭제합니다. |
| [Dispose](../../aspose.gis/multistreampath/dispose/)() | 객체와 그 내용을 파괴합니다. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | 이 [`AbstractPath`](../abstractpath/)의 확장자를 반환합니다. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | 이 [`AbstractPath`](../abstractpath/)의 파일 이름과 확장자를 반환합니다. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | 이 [`AbstractPath`](../abstractpath/)의 파일 이름을 확장자 없이 반환합니다. |
| override [IsFile](../../aspose.gis/multistreampath/isfile/)() | 이 경로가 읽기용으로 열 수 있는 기존 파일을 가리키는지 여부를 나타내는 값을 가져옵니다. |
| override [ListDirectory](../../aspose.gis/multistreampath/listdirectory/)() | `AbstractPath`가 디렉터리인 경우, 이 내부에 위치한 경로들을 반환합니다. |
| override [Open](../../aspose.gis/multistreampath/open/)(FileAccess) | 데이터에 접근하기 위한 경로로, 열려 있는 스트리밍 다중 파일 형식 집합을 추상화합니다. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | 파일 확장자가 지정된 값으로 변경된 새로운 [`AbstractPath`](../abstractpath/)을 반환합니다. |

### 또 보기

* class [AbstractPath](../abstractpath/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


