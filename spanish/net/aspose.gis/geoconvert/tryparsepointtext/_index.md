---
title: "GeoConvert.TryParsePointText"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método GeoConvert. Convierte la cadena que contiene coordenadas a un objeto IPoint. El valor de retorno indica si la conversión tuvo éxito o falló."
type: docs
weight: 30
url: /es/net/aspose.gis/geoconvert/tryparsepointtext/
---
## GeoConvert.TryParsePointText method

Convierte la cadena que contiene coordenadas a un objeto IPoint. El valor de retorno indica si la conversión tuvo éxito o falló.

```csharp
public static bool TryParsePointText(string text, out IPoint point)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| texto | String | Una cadena que contiene coordenadas para convertir. La cadena debe contener tanto la latitud como la longitud. Las coordenadas deben estar separadas por espacios, por coma o por punto y coma. |
| punto | IPoint& | Cuando este método devuelve, contiene el objeto IPoint con las coordenadas analizadas, si la conversión tuvo éxito, o null si la conversión falló. |

### Valor devuelto

True si el texto se analizó correctamente, de lo contrario False.

## Observaciones

Ejemplos: \"80° 151°\", \"74°50.82', 172°08.21'\", \"80°;151°\", \"2CMB\", \"2CMB6682893142\", \"2C MB 66828 93142\", \"WMAQ12405535\".

### Ver también

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


