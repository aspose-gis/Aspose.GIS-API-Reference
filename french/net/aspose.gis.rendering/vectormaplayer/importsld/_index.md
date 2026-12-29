---
title: "VectorMapLayer.ImportSld"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode VectorMapLayer. Importe le style à partir du fichier Styled Layer Descriptor situé au chemin spécifié"
type: docs
weight: 60
url: /fr/net/aspose.gis.rendering/vectormaplayer/importsld/
---
## ImportSld(string, SldImportOptions) {#importsld_1}

Importe le style depuis le fichier Styled Layer Descriptor situé au chemin spécifié.

```csharp
public void ImportSld(string path, SldImportOptions options = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier Styled Layer Descriptor. |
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

---

## ImportSld(AbstractPath, SldImportOptions) {#importsld}

Importe le style depuis le fichier Styled Layer Descriptor situé au chemin spécifié.

```csharp
public void ImportSld(AbstractPath path, SldImportOptions options = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier Styled Layer Descriptor. |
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

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


