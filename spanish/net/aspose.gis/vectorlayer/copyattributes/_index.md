---
title: "VectorLayer.CopyAttributes"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método VectorLayer. Copia atributos de otro VectorLayer a este"
type: docs
weight: 110
url: /es/net/aspose.gis/vectorlayer/copyattributes/
---
## CopyAttributes(FeaturesSequence) {#copyattributes}

Copia atributos de otro [`VectorLayer`](../) a este.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | La secuencia de características de la cual copiar atributos. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La capa de entrada es `null`. |

### Ver también

* class [FeaturesSequence](../../featuressequence/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## CopyAttributes(FeaturesSequence, IAttributesConverter) {#copyattributes_1}

Copia atributos de otro [`VectorLayer`](../) a este.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence, IAttributesConverter converter)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | La secuencia de características de la cual copiar atributos. |
| converter | IAttributesConverter | Una instancia del [`IAttributesConverter`](../../iattributesconverter/) personalizado que procesará los atributos uno por uno. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La capa de entrada es `null`. |

### Ver también

* class [FeaturesSequence](../../featuressequence/)
* interface [IAttributesConverter](../../iattributesconverter/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


