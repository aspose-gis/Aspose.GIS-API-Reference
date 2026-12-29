---
title: "FileGdbOptions.XYTolerance"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété FileGdbOptions. Tolérance d'accrochage X et Y"
type: docs
weight: 100
url: /fr/net/aspose.gis.formats.filegdb/filegdboptions/xytolerance/
---
## FileGdbOptions.XYTolerance property

Tolérance d'accrochage X et Y.

```csharp
public double? XYTolerance { get; set; }
```

## Remarques

Ceci est une option de création et n'affecte pas la lecture ni la modification. Ce paramètre contrôle une tolérance d'accrochage utilisée pour les fonctionnalités avancées d'ArcGIS. Il n'affecte pas le comportement d'Aspose.GIS, mais il peut être utilisé par ArcGIS. L'unité du paramètre est l'unité du système de référence spatiale. Si elle est définie sur `null`, la valeur par défaut est utilisée. La valeur par défaut dépend du système de référence spatiale et est égale à 0,000000008983153 degrés pour les systèmes géographiques ou 0,001 mètres pour les systèmes projetés (les valeurs sont transformées en unités du système de référence spatiale). Si le système de référence spatiale est inconnu, la valeur par défaut est 0,001.

### Voir aussi

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


