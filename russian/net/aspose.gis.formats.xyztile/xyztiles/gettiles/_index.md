---
title: "XyzTiles.GetTiles"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод XyzTiles. Загружает плитки по пространственной ограничивающей рамке и уровню масштабирования"
type: docs
weight: 40
url: /ru/net/aspose.gis.formats.xyztile/xyztiles/gettiles/
---
## XyzTiles.GetTiles method

Загружает тайлы по пространственному ограничивающему прямоугольнику и уровню масштабирования.

```csharp
public IEnumerable<WebTile> GetTiles(int zoom, Extent extent)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| масштаб | Int32 | Уровень масштабирования для загрузки плиток. Наивысший уровень масштабирования — 0. Большинство поставщиков плиток имеют около 22 максимальных уровней масштабирования. |
| область | Область | Ограничивающая рамка для загрузки плиток. Если не указано, будет использована пространственная ссылка Wgs84. |

### Возвращаемое значение

Веб‑плитки.

### См. также

* class [WebTile](../../../aspose.gis.raster.web/webtile/)
* class [Extent](../../../aspose.gis/extent/)
* class [XyzTiles](../)
* namespace [Aspose.Gis.Formats.XyzTile](../../xyztiles/)
* assembly [Aspose.GIS](../../../)


