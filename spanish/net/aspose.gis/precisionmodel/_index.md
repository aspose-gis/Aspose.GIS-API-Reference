---
title: "Clase PrecisionModel"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.PrecisionModel. PrecisionModel especifica un número de dígitos significativos en una coordenada"
type: docs
weight: 3700
url: /es/net/aspose.gis/precisionmodel/
---
## PrecisionModel class

`PrecisionModel` especifica un número de dígitos significativos en una coordenada.

```csharp
public abstract class PrecisionModel : IEquatable<PrecisionModel>
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| static [Exact](../../aspose.gis/precisionmodel/exact/) { get; } | Devuelve un modelo de precisión exacto. Según el modelo de precisión exacto, todos los dígitos en un valor double son significativos. |
| [IsExact](../../aspose.gis/precisionmodel/isexact/) { get; } | Obtiene un valor que indica si este modelo de precisión es exacto. |
| [IsRounding](../../aspose.gis/precisionmodel/isrounding/) { get; } | Obtiene un valor que indica si este modelo de precisión es de redondeo. |
| abstract [SignificantDigits](../../aspose.gis/precisionmodel/significantdigits/) { get; } | Obtiene el número de dígitos significativos en un modelo de precisión si es de redondeo. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [Rounding](../../aspose.gis/precisionmodel/rounding/)(int) | Devuelve un modelo de precisión de redondeo. Según el modelo de precisión de redondeo, solo un número limitado de dígitos son significativos. |
| override [Equals](../../aspose.gis/precisionmodel/equals/#equals_1)(object) | Indica si el objeto actual es igual a otro objeto del mismo tipo. |
| [Equals](../../aspose.gis/precisionmodel/equals/#equals)(PrecisionModel) | Indica si el objeto actual es igual a otro objeto del mismo tipo. |
| override [GetHashCode](../../aspose.gis/precisionmodel/gethashcode/)() | Sirve como la función hash predeterminada. |
| [operator ==](../../aspose.gis/precisionmodel/op_equality/) | Implementa el operador ==. |
| [operator !=](../../aspose.gis/precisionmodel/op_inequality/) | Implementa el operador !=. |

## Observaciones

Existen dos tipos de PrecisionModel: Exact `PrecisionModel` (todos los dígitos son significativos); Rounded `PrecisionModel` (algunos dígitos son significativos). Un `PrecisionModel` puede establecerse en [`VectorLayer`](../vectorlayer/) mediante [`DriverOptions`](../driveroptions/) para redondear coordenadas al escribir o leer geometrías.

### Ver también

* property [XYPrecisionModel](../driveroptions/xyprecisionmodel/)
* property [ZPrecisionModel](../driveroptions/zprecisionmodel/)
* property [MPrecisionModel](../driveroptions/mprecisionmodel/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


