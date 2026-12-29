---
title: "Classe Metered"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Metered. Fornisce metodi per impostare la chiave a consumo"
type: docs
weight: 3420
url: /it/net/aspose.gis/metered/
---
## Metered class

Fornisce metodi per impostare la chiave a consumo.

```csharp
public class Metered
```

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [GetConsumptionCredit](../../aspose.gis/metered/getconsumptioncredit/)() | Ottiene il credito di consumo |
| static [GetConsumptionQuantity](../../aspose.gis/metered/getconsumptionquantity/)() | Ottiene la dimensione del file di consumo |
| static [ResetMeteredKey](../../aspose.gis/metered/resetmeteredkey/)() | Rimuove la licenza precedentemente configurata |
| static [SetMeteredKey](../../aspose.gis/metered/setmeteredkey/)(string, string) | Imposta la chiave pubblica e privata a consumo |

## Esempi

In questo esempio, verrà tentato di impostare la chiave pubblica e privata a consumo

```csharp
[C#]

Metered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Metered.SetMeteredKey("PublicKey", "PrivateKey")
```

Il file jar del componente:

```csharp
Metered.setMeteredKey("PublicKey", "PrivateKey");
```

### Vedi anche

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


