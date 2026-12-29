---
title: "Класс Metered"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Metered. Предоставляет методы для установки измеряемого ключа"
type: docs
weight: 3420
url: /ru/net/aspose.gis/metered/
---
## Metered class

Предоставляет методы для установки измеряемого ключа.

```csharp
public class Metered
```

## Методы

| Имя | Описание |
| --- | --- |
| static [GetConsumptionCredit](../../aspose.gis/metered/getconsumptioncredit/)() | Получает кредит потребления |
| static [GetConsumptionQuantity](../../aspose.gis/metered/getconsumptionquantity/)() | Получает размер файла потребления |
| static [ResetMeteredKey](../../aspose.gis/metered/resetmeteredkey/)() | Удаляет ранее установленную лицензию |
| static [SetMeteredKey](../../aspose.gis/metered/setmeteredkey/)(string, string) | Устанавливает публичный и приватный измеряемый ключ |

## Примеры

В этом примере будет предпринята попытка установить публичный и приватный измеряемый ключ

```csharp
[C#]

Metered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Metered.SetMeteredKey("PublicKey", "PrivateKey")
```

файл jar компонента:

```csharp
Metered.setMeteredKey("PublicKey", "PrivateKey");
```

### См. также

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


