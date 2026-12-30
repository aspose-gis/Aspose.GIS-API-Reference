---
title: "Clase SimpleLabeling"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Aspose.Gis.Rendering.Labelings.SimpleLabeling class. Un etiquetado simple coloca una etiqueta en cada entidad"
type: docs
weight: 4150
url: /es/net/aspose.gis.rendering.labelings/simplelabeling/
---
## SimpleLabeling class

Un etiquetado simple coloca una etiqueta en cada característica.

```csharp
public class SimpleLabeling : Labeling
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [SimpleLabeling](simplelabeling/#constructor)() | Inicializa una nueva instancia de la clase `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_1)(SimpleLabeling) | Inicializa una nueva instancia de la clase `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_2)(string) | Inicializa una nueva instancia de la clase `SimpleLabeling`. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [FeatureBasedConfiguration](../../aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/) { get; set; } | Una devolución de llamada que se usa para configurar este etiquetado antes de procesar una entidad. |
| [FontColor](../../aspose.gis.rendering.labelings/simplelabeling/fontcolor/) { get; set; } | Determina el color del texto. |
| [FontFamily](../../aspose.gis.rendering.labelings/simplelabeling/fontfamily/) { get; set; } | Familia tipográfica a usar para renderizar texto. El valor predeterminado depende del sistema. |
| [FontSize](../../aspose.gis.rendering.labelings/simplelabeling/fontsize/) { get; set; } | Tamaño del texto. |
| [FontStyle](../../aspose.gis.rendering.labelings/simplelabeling/fontstyle/) { get; set; } | Estilo a aplicar al texto. |
| [GeometryExpression](../../aspose.gis.rendering.labelings/simplelabeling/geometryexpression/) { get; set; } | Proporciona una forma de sustituir la geometría de la entidad por una modificada para el etiquetado. Esta devolución de llamada se invoca por primera vez después de [`FeatureBasedConfiguration`](./featurebasedconfiguration/). El valor predeterminado es `null` (usar la geometría de la entidad tal cual). |
| [HaloColor](../../aspose.gis.rendering.labelings/simplelabeling/halocolor/) { get; set; } | Color del halo (trazo) alrededor del texto. |
| [HaloSize](../../aspose.gis.rendering.labelings/simplelabeling/halosize/) { get; set; } | Tamaño del halo (trazo) alrededor del texto. |
| [LabelAttribute](../../aspose.gis.rendering.labelings/simplelabeling/labelattribute/) { get; set; } | Nombre del atributo a usar como fuente de etiquetas. Se ignora si [`LabelExpression`](./labelexpression/) está establecida. Se debe establecer ya sea [`LabelAttribute`](./labelattribute/) o [`LabelExpression`](./labelexpression/) antes de renderizar; de lo contrario se lanza InvalidOperationException. |
| [LabelExpression](../../aspose.gis.rendering.labelings/simplelabeling/labelexpression/) { get; set; } | Proporciona una forma de personalizar y formatear el texto de la etiqueta. Si se establece, sobrescribe [`LabelAttribute`](./labelattribute/). Se debe establecer ya sea [`LabelAttribute`](./labelattribute/) o [`LabelExpression`](./labelexpression/) antes de renderizar; de lo contrario se lanza InvalidOperationException. |
| [MultipartMode](../../aspose.gis.rendering.labelings/simplelabeling/multipartmode/) { get; set; } | Especifica el comportamiento de renderizado para geometrías multipartes. El valor predeterminado es All. |
| [Placement](../../aspose.gis.rendering.labelings/simplelabeling/placement/) { get; set; } | La colocación de etiquetas especifica cómo se colocan las etiquetas en relación con las geometrías de la entidad. |
| [Priority](../../aspose.gis.rendering.labelings/simplelabeling/priority/) { get; set; } | Indica la prioridad de esta etiqueta en caso de que se superponga con otra etiqueta. La etiqueta con menor prioridad no se renderiza. El valor predeterminado es 1000. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Clone](../../aspose.gis.rendering.labelings/simplelabeling/clone/)() | Clona esta instancia. |

### Ver también

* class [Labeling](../labeling/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


