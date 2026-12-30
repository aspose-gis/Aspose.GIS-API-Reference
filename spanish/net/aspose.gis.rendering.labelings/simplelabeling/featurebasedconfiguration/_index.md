---
title: "SimpleLabeling.FeatureBasedConfiguration"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad de SimpleLabeling. Una función de devolución de llamada que se usa para configurar este etiquetado antes de procesar una entidad"
type: docs
weight: 20
url: /es/net/aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/
---
## SimpleLabeling.FeatureBasedConfiguration property

Una devolución de llamada que se usa para configurar este etiquetado antes de procesar una entidad.

```csharp
public Action<Feature, SimpleLabeling> FeatureBasedConfiguration { get; set; }
```

## Observaciones

Esta devolución de llamada se invoca antes de etiquetar cada característica. Acepta una característica que está a punto de ser etiquetada y una copia de este etiquetado. Al cambiar las propiedades de la copia, es posible actualizar el comportamiento del etiquetado según los atributos de la característica.

### Ver también

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)


