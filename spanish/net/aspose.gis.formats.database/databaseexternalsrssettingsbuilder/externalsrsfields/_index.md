---
title: "DatabaseExternalSrsSettingsBuilder.ExternalSrsFields"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método DatabaseExternalSrsSettingsBuilder. Especifica nombres de campos especiales desde los cuales leer información sobre sistemas de referencia espacial solicitados adicionalmente"
type: docs
weight: 20
url: /es/net/aspose.gis.formats.database/databaseexternalsrssettingsbuilder/externalsrsfields/
---
## DatabaseExternalSrsSettingsBuilder.ExternalSrsFields method

Especifica nombres de campos especiales desde los cuales leer información sobre los sistemas de referencia espacial solicitados adicionalmente.

```csharp
public DatabaseExternalSrsSettingsBuilder ExternalSrsFields(string authSridField, 
    string srTextField)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| authSridField | String | Campo para leer el id de referencia espacial, por defecto: auth_srid. |
| srTextField | String | Campo para leer el sistema de coordenadas espaciales representado por WKT, por defecto: srtext. |

### Valor devuelto

[`DatabaseExternalSrsSettingsBuilder`](../)

## Observaciones

No es necesario establecerlo si sus campos tienen los nombres predeterminados auth_srid y srtext.

### Ver también

* class [DatabaseExternalSrsSettingsBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databaseexternalsrssettingsbuilder/)
* assembly [Aspose.GIS](../../../)


