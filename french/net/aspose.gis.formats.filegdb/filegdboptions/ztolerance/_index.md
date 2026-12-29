---
title: "FileGdbOptions.ZTolerance"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété FileGdbOptions. Tolérance d'accrochage Z"
type: docs
weight: 110
url: /fr/net/aspose.gis.formats.filegdb/filegdboptions/ztolerance/
---
## FileGdbOptions.ZTolerance property

Tolérance d'accrochage Z.

```csharp
public double? ZTolerance { get; set; }
```

## Remarques

Il s'agit d'une option de création et elle n'affecte pas la lecture et la modification. Ce paramètre contrôle une tolérance d'accrochage utilisée pour les fonctionnalités avancées d'ArcGIS. Il n'affecte pas le comportement d'Aspose.GIS, mais il peut être utilisé par ArcGIS. L'unité du paramètre est l'unité du système de référence spatiale. Si elle est définie sur `null`, la valeur par défaut est utilisée. Si le système de référence spatiale est inconnu ou possède moins de trois dimensions, la valeur par défaut est 0,001. Si le système de référence spatiale possède trois dimensions, la valeur par défaut est 0,001 mètres convertis dans l'unité de la troisième dimension.

### Voir aussi

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


