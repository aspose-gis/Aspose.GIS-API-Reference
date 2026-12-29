---
title: "Map.Render"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Map. Rend la carte dans un fichier"
type: docs
weight: 140
url: /fr/net/aspose.gis.rendering/map/render/
---
## Render(string, Renderer) {#render_1}

Rend la carte dans un fichier.

```csharp
public void Render(string outputPath, Renderer renderer)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| outputPath | String | Chemin du fichier de sortie. |
| renderer | Renderer | Renderer à utiliser. |

### Voir aussi

* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Render(AbstractPath, Renderer) {#render}

Rend la carte dans un fichier.

```csharp
public void Render(AbstractPath outputPath, Renderer renderer)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| outputPath | AbstractPath | Chemin du fichier de sortie. |
| renderer | Renderer | Renderer à utiliser. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Tout argument `null`. |
| IOException | Une erreur d’E/S s’est produite. |
| [GisException](../../../aspose.gis/gisexception/) | Une erreur lors du traitement ou de la lecture des données SIG. |

### Voir aussi

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


