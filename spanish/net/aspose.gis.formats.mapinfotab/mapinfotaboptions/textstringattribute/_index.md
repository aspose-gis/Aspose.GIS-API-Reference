---
title: "MapInfoTabOptions.TextStringAttribute"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad MapInfoTabOptions. Especifica el nombre del atributo que representa el texto del objeto gráfico Text"
type: docs
weight: 40
url: /es/net/aspose.gis.formats.mapinfotab/mapinfotaboptions/textstringattribute/
---
## MapInfoTabOptions.TextStringAttribute property

Especifica el nombre del atributo que representa el texto del objeto gráfico 'Text'.

```csharp
public string TextStringAttribute { get; set; }
```

## Observaciones

El formato MapInfo Tab especifica un objeto gráfico de tipo 'Text'. El objeto gráfico 'Text' representa una etiqueta en un mapa. Exportamos los objetos gráficos 'Text' como un [`Feature`](../../../aspose.gis/feature/) con geometría [`Polygon`](../../../aspose.gis.geometries/polygon/) que delimita la etiqueta. El texto de la etiqueta se exporta como [`FeatureAttribute`](../../../aspose.gis/featureattribute/). Esta propiedad especifica el nombre del atributo que se utiliza para exportar el texto de la etiqueta. El valor predeterminado es `\"textstring\"`.

### Ver también

* class [MapInfoTabOptions](../)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../mapinfotaboptions/)
* assembly [Aspose.GIS](../../../)


