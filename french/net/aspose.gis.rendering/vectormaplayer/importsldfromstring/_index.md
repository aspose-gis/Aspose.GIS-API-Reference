---
title: "VectorMapLayer.ImportSldFromString"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode VectorMapLayer. Importe le style à partir de la chaîne Styled Layer Descriptor spécifiée"
type: docs
weight: 70
url: /fr/net/aspose.gis.rendering/vectormaplayer/importsldfromstring/
---
## VectorMapLayer.ImportSldFromString method

Importe le style depuis la chaîne Styled Layer Descriptor spécifiée.

```csharp
public void ImportSldFromString(string sld, SldImportOptions options = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| sld | String | Styled Layer Descriptor. |
| options | SldImportOptions | Options d'importation. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| XmlException | Une erreur s'est produite lors de l'analyse du XML. |
| FormatException | Aucun style SLD n'a été trouvé dans le XML. |

## Remarques

Cette méthode écrase la valeur de la propriété [`Symbolizer`](../symbolizer/).

### Voir aussi

* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


