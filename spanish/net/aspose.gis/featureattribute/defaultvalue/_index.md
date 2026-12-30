---
title: "FeatureAttribute.DefaultValue"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "FeatureAttribute propiedad. Obtiene o establece un valor para el atributo que indica datos faltantes"
type: docs
weight: 50
url: /es/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

Obtiene o establece un valor para el atributo, que indica datos faltantes.

```csharp
public object DefaultValue { get; set; }
```

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | El atributo está bloqueado. |
| InvalidOperationException | El atributo no permite valores `null`. |

## Observaciones

Este es el valor que representa una pieza de información faltante, cuando un atributo no permite el valor `null`. Para los atributos que sí permiten valores `null` ([`CanBeNull`](../canbenull/) == `true`), `DefaultValue` es `null` a menos que se cambie explícitamente.

### Ver también

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)


