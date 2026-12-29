---
title: "クラス Metered"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Metered クラス。メータキーを設定するためのメソッドを提供します"
type: docs
weight: 3420
url: /ja/net/aspose.gis/metered/
---
## Metered class

メーターキーを設定するためのメソッドを提供します。

```csharp
public class Metered
```

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [GetConsumptionCredit](../../aspose.gis/metered/getconsumptioncredit/)() | 消費クレジットを取得します |
| static [GetConsumptionQuantity](../../aspose.gis/metered/getconsumptionquantity/)() | 消費ファイルサイズを取得します |
| static [ResetMeteredKey](../../aspose.gis/metered/resetmeteredkey/)() | 以前に設定されたライセンスを削除します |
| static [SetMeteredKey](../../aspose.gis/metered/setmeteredkey/)(string, string) | メータの公開キーと秘密キーを設定します |

## 例

この例では、メータの公開キーと秘密キーを設定しようとします

```csharp
[C#]

Metered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Metered.SetMeteredKey("PublicKey", "PrivateKey")
```

コンポーネントの JAR ファイル:

```csharp
Metered.setMeteredKey("PublicKey", "PrivateKey");
```

### 関連項目

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


