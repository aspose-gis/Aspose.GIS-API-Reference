---
title: "SpatialReferenceSystem.CreateLocal"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método SpatialReferenceSystem. Crear un Sistema de Referencia Espacial local"
type: docs
weight: 370
url: /es/net/aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/
---
## SpatialReferenceSystem.CreateLocal method

Cree un Sistema de Referencia Espacial local.

```csharp
public static LocalSpatialReferenceSystem CreateLocal(string name, LocalDatum datum, Unit unit, 
    ICollection<Axis> axises, Identifier identifier = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | String | Nombre del Sistema de Referencia Espacial. |
| datum | LocalDatum | Datum a usar en SRS. |
| unidad | Unidad | Unidad a usar en SRS. |
| ejes | ICollection`1 | Ejes a usar en SRS. Debe no estar vacío |
| identificador | Identificador | Identificador que se adjuntará al SRS. Adjuntar un Identificador no modificará otros parámetros del SRS. Depende de ti asegurar la consistencia del identificador y los parámetros del SRS. |

### Valor devuelto

Nuevo Sistema de Referencia Espacial local.

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | Debe haber al menos un eje. |
| InvalidOperationException | *ejes* está vacío. |
| ArgumentNullException | Cualquier argumento, excepto *identificador*, es nulo. |

### Ver también

* class [LocalSpatialReferenceSystem](../../localspatialreferencesystem/)
* class [LocalDatum](../../localdatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


