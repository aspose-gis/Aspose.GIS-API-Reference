---
title: "MapInfoInterchangeOptions.TextStringAttribute"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad MapInfoInterchangeOptions. Especifica el nombre del atributo que representa el texto del objeto gráfico Text"
type: docs
weight: 20
url: /es/net/aspose.gis.formats.mapinfointerchange/mapinfointerchangeoptions/textstringattribute/
---
## MapInfoInterchangeOptions.TextStringAttribute property

Especifica el nombre del atributo que representa el texto del objeto gráfico 'Text'.

```csharp
public string TextStringAttribute { get; set; }
```

## Observaciones

El formato de intercambio MapInfo especifica un objeto gráfico de tipo 'Text'. El objeto gráfico 'Text' representa una etiqueta en un mapa. Exportamos los objetos gráficos 'Text' como un [`Feature`](../../../aspose.gis/feature/) con geometría [`Polygon`](../../../aspose.gis.geometries/polygon/) que delimita la etiqueta. El texto de la etiqueta se exporta como [`FeatureAttribute`](../../../aspose.gis/featureattribute/). Esta propiedad especifica el nombre del atributo que se utiliza para exportar el texto de la etiqueta. El valor predeterminado es `\"textstring\"`.

### Ver también

* class [MapInfoInterchangeOptions](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangeoptions/)
* assembly [Aspose.GIS](../../../)


