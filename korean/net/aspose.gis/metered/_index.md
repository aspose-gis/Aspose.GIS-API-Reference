---
title: "클래스 Metered"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Metered 클래스. 메터링된 키를 설정하는 메서드를 제공합니다."
type: docs
weight: 3420
url: /ko/net/aspose.gis/metered/
---
## Metered class

계량 키를 설정하는 메서드를 제공합니다.

```csharp
public class Metered
```

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [GetConsumptionCredit](../../aspose.gis/metered/getconsumptioncredit/)() | 소비 크레딧을 가져옵니다. |
| static [GetConsumptionQuantity](../../aspose.gis/metered/getconsumptionquantity/)() | 소비 파일 크기를 가져옵니다. |
| static [ResetMeteredKey](../../aspose.gis/metered/resetmeteredkey/)() | 이전에 설정된 라이선스를 제거합니다. |
| static [SetMeteredKey](../../aspose.gis/metered/setmeteredkey/)(string, string) | 메터링된 공개 및 개인 키를 설정합니다. |

## 예제

이 예제에서는 메터링된 공개 및 개인 키를 설정하려고 시도합니다.

```csharp
[C#]

Metered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Metered.SetMeteredKey("PublicKey", "PrivateKey")
```

구성 요소 jar 파일:

```csharp
Metered.setMeteredKey("PublicKey", "PrivateKey");
```

### 또 보기

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


