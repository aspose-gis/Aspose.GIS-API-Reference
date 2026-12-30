---
title: "Clase Metered"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Metered. Proporciona métodos para establecer la clave medida"
type: docs
weight: 3420
url: /es/net/aspose.gis/metered/
---
## Metered class

Proporciona métodos para establecer la clave de medición.

```csharp
public class Metered
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [GetConsumptionCredit](../../aspose.gis/metered/getconsumptioncredit/)() | Obtiene el crédito de consumo |
| static [GetConsumptionQuantity](../../aspose.gis/metered/getconsumptionquantity/)() | Obtiene el tamaño del archivo de consumo |
| static [ResetMeteredKey](../../aspose.gis/metered/resetmeteredkey/)() | Elimina la licencia configurada previamente |
| static [SetMeteredKey](../../aspose.gis/metered/setmeteredkey/)(string, string) | Establece la clave pública y privada medida |

## Ejemplos

En este ejemplo, se intentará establecer la clave pública y privada medida

```csharp
[C#]

Metered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Metered.SetMeteredKey("PublicKey", "PrivateKey")
```

el archivo jar del componente:

```csharp
Metered.setMeteredKey("PublicKey", "PrivateKey");
```

### Ver también

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


