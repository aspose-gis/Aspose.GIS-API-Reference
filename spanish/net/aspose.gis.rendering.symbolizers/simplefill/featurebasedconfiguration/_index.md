---
title: "SimpleFill.FeatureBasedConfiguration"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad SimpleFill. Un callback que se usa para configurar este simbolizador antes de renderizar una entidad"
type: docs
weight: 20
url: /es/net/aspose.gis.rendering.symbolizers/simplefill/featurebasedconfiguration/
---
## SimpleFill.FeatureBasedConfiguration property

Una devolución de llamada que se usa para configurar este simbolizador antes de renderizar una entidad.

```csharp
public Action<Feature, SimpleFill> FeatureBasedConfiguration { get; set; }
```

## Observaciones

Este callback se invoca antes de renderizar cada entidad. Acepta una entidad que está a punto de ser renderizada y una copia de este simbolizador. Al cambiar las propiedades de la copia, es posible actualizar el comportamiento del simbolizador según los atributos de la entidad.

### Ver también

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleFill](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../simplefill/)
* assembly [Aspose.GIS](../../../)


