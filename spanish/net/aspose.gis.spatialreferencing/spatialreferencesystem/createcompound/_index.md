---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método SpatialReferenceSystem. Crear SRS compuesto"
type: docs
weight: 340
url: /es/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

Cree un SRS compuesto.

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | String | Nombre del nuevo SRS. |
| cabeza | SpatialReferenceSystem | SRS de cabeza del nuevo SRS. |
| cola | SpatialReferenceSystem | SRS de cola del nuevo SRS. |
| identificador | Identificador | Identificador que se adjuntará al SRS. Adjuntar un Identificador no modificará otros parámetros del SRS. Depende de ti asegurar la consistencia del identificador y los parámetros del SRS. |

### Valor devuelto

Nuevo SRS compuesto.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | Cualquier argumento excepto *identifier* es `null`. |
| InvalidOperationException | *head* o *tail* son SRS compuestos por sí mismos. |

### Ver también

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


