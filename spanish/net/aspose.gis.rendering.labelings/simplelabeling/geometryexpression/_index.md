---
title: "SimpleLabeling.GeometryExpression"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad SimpleLabeling. Proporciona una forma de sustituir la geometría de la característica por una modificada para el etiquetado. Esta devolución de llamada se invoca por primera vez después de FeatureBasedConfiguration. El valor predeterminado es null, usa la geometría de la característica tal como está."
type: docs
weight: 70
url: /es/net/aspose.gis.rendering.labelings/simplelabeling/geometryexpression/
---
## SimpleLabeling.GeometryExpression property

Proporciona una forma de sustituir la geometría de la característica por una modificada para el etiquetado. Esta devolución de llamada se invoca por primera vez después de [`FeatureBasedConfiguration`](../featurebasedconfiguration/). El valor predeterminado es `null` (usa la geometría de la característica tal como está).

```csharp
public Func<Feature, IGeometry> GeometryExpression { get; set; }
```

### Ver también

* class [Feature](../../../aspose.gis/feature/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)


