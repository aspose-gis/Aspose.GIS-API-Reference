---
title: "MarkerLine.FeatureBasedConfiguration"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad MarkerLine. Una función de devolución de llamada que se utiliza para configurar este simbolizador antes de renderizar una entidad"
type: docs
weight: 20
url: /es/net/aspose.gis.rendering.symbolizers/markerline/featurebasedconfiguration/
---
## MarkerLine.FeatureBasedConfiguration property

Una devolución de llamada que se usa para configurar este simbolizador antes de renderizar una entidad.

```csharp
public Action<Feature, MarkerLine> FeatureBasedConfiguration { get; set; }
```

## Observaciones

Este callback se invoca antes de renderizar cada entidad. Acepta una entidad que está a punto de ser renderizada y una copia de este simbolizador. Al cambiar las propiedades de la copia, es posible actualizar el comportamiento del simbolizador según los atributos de la entidad.

### Ver también

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerLine](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markerline/)
* assembly [Aspose.GIS](../../../)


