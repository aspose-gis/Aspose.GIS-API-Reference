---
title: "XyzTiles.GetTiles"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode XyzTiles. Charge les tuiles par la boîte englobante spatiale et le niveau de zoom"
type: docs
weight: 40
url: /fr/net/aspose.gis.formats.xyztile/xyztiles/gettiles/
---
## XyzTiles.GetTiles method

Charge les tuiles selon la boîte englobante spatiale et le niveau de zoom.

```csharp
public IEnumerable<WebTile> GetTiles(int zoom, Extent extent)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| zoom | Int32 | Le niveau de zoom pour charger les tuiles. Le niveau de zoom le plus élevé est 0. La plupart des fournisseurs de tuiles ont environ 22 niveaux de zoom maximum. |
| étendue | Étendue | La boîte englobante pour charger les tuiles. La référence spatiale Wgs84 sera utilisée si elle est manquante. |

### Valeur de retour

Les tuiles web.

### Voir aussi

* class [WebTile](../../../aspose.gis.raster.web/webtile/)
* class [Extent](../../../aspose.gis/extent/)
* class [XyzTiles](../)
* namespace [Aspose.Gis.Formats.XyzTile](../../xyztiles/)
* assembly [Aspose.GIS](../../../)


