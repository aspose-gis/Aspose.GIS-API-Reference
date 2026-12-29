---
title: "SpatialReferenceSystem.IsCompound"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété SpatialReferenceSystem. Retourne si ce SRS est composé d'une union de deux SRS. Les combinaisons suivantes de SRS dans un SRS composé sont considérées valides Geographic SRS Vertical SRS dans ce cas le type du SRS composé sera Geographic. Projected SRS Vertical SRS dans ce cas le type du SRS composé sera Projected. Si la combinaison de SRS diffère, le type du SRS composé sera Unknown"
type: docs
weight: 130
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/
---
## SpatialReferenceSystem.IsCompound property

Renvoie si ce SRS est composé (une union de deux SRS). Les combinaisons suivantes de SRS dans un SRS composé sont considérées comme valides : Geographic SRS + Vertical SRS, auquel cas le type du SRS composé sera Geographic. Projected SRS + Vertical SRS, auquel cas le type du SRS composé sera Projected. Si la combinaison des SRS diffère, le type du SRS composé sera Unknown.

```csharp
public virtual bool IsCompound { get; }
```

## Remarques

En WKT, c’est COMPD_CS.

### Voir aussi

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


