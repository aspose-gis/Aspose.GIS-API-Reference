---
title: "Map.Render"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Map メソッド。 マップをファイルにレンダリングします。"
type: docs
weight: 140
url: /ja/net/aspose.gis.rendering/map/render/
---
## Render(string, Renderer) {#render_1}

マップをファイルにレンダリングします。

```csharp
public void Render(string outputPath, Renderer renderer)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| outputPath | String | 出力ファイルへのパスです。 |
| renderer | Renderer | 使用する Renderer。 |

### 関連項目

* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Render(AbstractPath, Renderer) {#render}

マップをファイルにレンダリングします。

```csharp
public void Render(AbstractPath outputPath, Renderer renderer)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| outputPath | AbstractPath | 出力ファイルへのパスです。 |
| renderer | Renderer | 使用する Renderer。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 任意の引数 `null`。 |
| IOException | I/O エラーが発生しました。 |
| [GisException](../../../aspose.gis/gisexception/) | GIS データの処理または読み取り中にエラーが発生しました。 |

### 関連項目

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


