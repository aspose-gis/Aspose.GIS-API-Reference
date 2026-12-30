---
title: "Map.Render"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Map yöntemi. Haritayı bir dosyaya renderlar."
type: docs
weight: 140
url: /tr/net/aspose.gis.rendering/map/render/
---
## Render(string, Renderer) {#render_1}

Haritayı bir dosyaya render eder.

```csharp
public void Render(string outputPath, Renderer renderer)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| outputPath | String | Çıktı dosyasının yolu. |
| renderer | Renderer | Kullanılacak Renderer. |

### Ayrıca Bakınız

* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Render(AbstractPath, Renderer) {#render}

Haritayı bir dosyaya render eder.

```csharp
public void Render(AbstractPath outputPath, Renderer renderer)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| outputPath | AbstractPath | Çıktı dosyasının yolu. |
| renderer | Renderer | Kullanılacak Renderer. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Herhangi bir argüman `null`. |
| IOException | Bir G/Ç hatası oluştu. |
| [GisException](../../../aspose.gis/gisexception/) | GIS verileri işlenirken veya okunurken bir hata oluştu. |

### Ayrıca Bakınız

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


