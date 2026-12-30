---
title: "Clase VectorMapLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Rendering.VectorMapLayer. Una capa dentro de Map que representa datos de capa vectorial"
type: docs
weight: 4450
url: /es/net/aspose.gis.rendering/vectormaplayer/
---
## VectorMapLayer class

Una capa dentro de [`Map`](../map/) que representa datos de capa vectorial.

```csharp
public class VectorMapLayer : MapLayer
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [VectorMapLayer](vectormaplayer/#constructor)(FeaturesSequence) | Crea una nueva instancia con simbolizador predeterminado. |
| [VectorMapLayer](vectormaplayer/#constructor_1)(FeaturesSequence, VectorSymbolizer) | Crea una nueva instancia con simbolizador predeterminado. |
| [VectorMapLayer](vectormaplayer/#constructor_6)(VectorLayer, bool) | Crea una nueva instancia con simbolizador predeterminado. |
| [VectorMapLayer](vectormaplayer/#constructor_5)(VectorLayer, VectorSymbolizer, bool) | Crea una nueva instancia. |
| [VectorMapLayer](vectormaplayer/#constructor_2)(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) | Crea una nueva instancia con simbolizador predeterminado. |
| [VectorMapLayer](vectormaplayer/#constructor_4)(VectorLayer, VectorSymbolizer, Labeling, bool) | Crea una nueva instancia. |
| [VectorMapLayer](vectormaplayer/#constructor_3)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Crea una nueva instancia. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [FeaturesSequence](../../aspose.gis.rendering/vectormaplayer/featuressequence/) { get; } | La secuencia de características representada por este `VectorMapLayer`. |
| [Labeling](../../aspose.gis.rendering/vectormaplayer/labeling/) { get; set; } | Especifica las opciones de deformación de la capa del mapa. |
| [Opacity](../../aspose.gis.rendering/maplayer/opacity/) { get; set; } | Opacidad de la capa. |
| [Symbolizer](../../aspose.gis.rendering/vectormaplayer/symbolizer/) { get; set; } | Simbolizador a usar para renderizar las características de la capa. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [Dispose](../../aspose.gis.rendering/vectormaplayer/dispose/)() | Libera recursos. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld)(AbstractPath, SldImportOptions) | Importa estilo desde el archivo Styled Layer Descriptor ubicado en la ruta especificada. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld_1)(string, SldImportOptions) | Importa estilo desde el archivo Styled Layer Descriptor ubicado en la ruta especificada. |
| [ImportSldFromString](../../aspose.gis.rendering/vectormaplayer/importsldfromstring/)(string, SldImportOptions) | Importa estilo desde la cadena Styled Layer Descriptor especificada. |

### Ver también

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


