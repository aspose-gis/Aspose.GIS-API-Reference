---
title: "클래스 AbstractPath"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.AbstractPath 클래스. AbstractPath는 로컬 파일 시스템, 원격 파일 저장소 또는 ZIP 아카이브와 같은 파일 시스템과 유사한 환경에서 고유한 위치를 지정하는 클래스들의 기본 클래스입니다."
type: docs
weight: 10
url: /ko/net/aspose.gis/abstractpath/
---
## AbstractPath class

`AbstractPath`는 로컬 파일 시스템, 원격 파일 저장소 또는 ZIP 아카이브와 같은 파일 시스템과 유사한 환경에서 고유한 위치를 지정하는 클래스들의 기본 클래스입니다.

```csharp
public abstract class AbstractPath
```

## 속성

| 이름 | 설명 |
| --- | --- |
| abstract [Location](../../aspose.gis/abstractpath/location/) { get; } | `AbstractPath`의 위치에 대한 문자열 표현을 가져옵니다. |
| abstract [Separator](../../aspose.gis/abstractpath/separator/) { get; } | 디렉터리 수준을 구분하는 구분 문자를 [`Location`](./location/) 문자열에서 가져옵니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [FromLocalPath](../../aspose.gis/abstractpath/fromlocalpath/)(string) | 로컬 파일 시스템의 위치를 나타내는 `AbstractPath`를 생성합니다. |
| static [FromStream](../../aspose.gis/abstractpath/fromstream/)(Stream) | 스트림으로부터 `AbstractPath`를 생성합니다. |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | 이 `AbstractPath`를 지정된 경로 구성 요소와 결합합니다. |
| abstract [Delete](../../aspose.gis/abstractpath/delete/)() | 이 경로가 가리키는 파일을 삭제합니다. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | 이 `AbstractPath`의 확장자를 반환합니다. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | 이 `AbstractPath`의 파일 이름과 확장자를 반환합니다. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | 이 `AbstractPath`의 확장자 없이 파일 이름을 반환합니다. |
| abstract [IsFile](../../aspose.gis/abstractpath/isfile/)() | 이 경로가 읽기용으로 열 수 있는 기존 파일을 가리키는지 여부를 나타내는 값을 가져옵니다. |
| abstract [ListDirectory](../../aspose.gis/abstractpath/listdirectory/)() | `AbstractPath`가 디렉터리인 경우, 이 내부에 위치한 경로들을 반환합니다. |
| abstract [Open](../../aspose.gis/abstractpath/open/)(FileAccess) | 이 `AbstractPath`를 파일로 엽니다. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | 파일 확장자를 지정된 값으로 변경한 새로운 `AbstractPath`를 반환합니다. |

## 비고

`AbstractPath`는 로컬 파일 시스템, 원격 파일 시스템 또는 Azure Blob 저장소와 같은 외부 스토리지 등에서 위치를 지정할 수 있습니다. 해당 위치는 존재하는 파일 객체나 디렉터리 객체를 가리킬 수도 있고, 존재하지 않을 수도 있으며, 그 환경에 적합한 다른 의미를 가질 수도 있습니다. 예를 들어, 로컬 파일 시스템의 위치를 나타내는 `AbstractPath` 파생 클래스는 기존 파일, 디렉터리 또는 아직 생성되지 않은 파일 시스템상의 위치를 가리킬 수 있습니다. `Aspose.GIS`에서 새로운 파일 시스템 유사 스토리지를 사용하려면 이 클래스를 상속하고 추상 메서드를 구현해야 합니다.

### 또 보기

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


