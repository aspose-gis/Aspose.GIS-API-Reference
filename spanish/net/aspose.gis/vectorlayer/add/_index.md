---
title: "VectorLayer.Add"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método VectorLayer. Añade una nueva entidad a la capa si el controlador de VectorLayers lo soporta."
type: docs
weight: 80
url: /es/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

Añade una nueva entidad a la capa, si el [`VectorLayer`](../) tiene un [`Driver`](../driver/) compatible.

```csharp
public virtual void Add(Feature feature)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| feature | Feature | La entidad a añadir. |

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | se lanza si la capa es de solo lectura. |

### Ver también

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

Añade una nueva entidad con el estilo especificado a la capa, si el [`VectorLayer`](../) tiene un [`Driver`](../driver/) compatible.

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| feature | Feature | La entidad a añadir. |
| style | IFeatureStyle | El estilo de la entidad. Use `null` para indicar que falta el estilo. |

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | se lanza si la capa no soporta estilos o si la capa es de solo lectura. |
| InvalidOperationException | se lanza si las capas editables no soportan estilos. |
| ArgumentException | se lanza si el estilo no coincide con el tipo de controlador. |

### Ver también

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


