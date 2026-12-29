---
title: "Map.Render"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Map. Отрисовывает карту в файл"
type: docs
weight: 140
url: /ru/net/aspose.gis.rendering/map/render/
---
## Render(string, Renderer) {#render_1}

Отрисовывает карту в файл.

```csharp
public void Render(string outputPath, Renderer renderer)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| outputPath | String | Путь к выходному файлу. |
| renderer | Renderer | Рендерер, который будет использоваться. |

### См. также

* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Render(AbstractPath, Renderer) {#render}

Отрисовывает карту в файл.

```csharp
public void Render(AbstractPath outputPath, Renderer renderer)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| outputPath | AbstractPath | Путь к выходному файлу. |
| renderer | Renderer | Рендерер, который будет использоваться. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Любой аргумент `null`. |
| IOException | Произошла ошибка ввода/вывода. |
| [GisException](../../../aspose.gis/gisexception/) | Ошибка при обработке или чтении GIS-данных. |

### См. также

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


