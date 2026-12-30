---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método FileGdbCoordinatePrecisionGrid. Crea un nuevo FileGdbCoordinatePrecisionGrid de modo que todos los valores dentro de un rectángulo sean representables"
type: docs
weight: 20
url: /es/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

Crea un nuevo `FileGdbCoordinatePrecisionGrid` de modo que todos los valores dentro de un rectángulo sean representables.

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| p1 | IPoint | Una esquina del rectángulo. |
| p2 | IPoint | Esquina opuesta del rectángulo. Debe tener las mismas dimensiones que *p1*. |

### Valor devuelto

El `FileGdbCoordinatePrecisionGrid` de modo que todos los valores dentro de un rectángulo sean representables. Los valores fuera del rectángulo no son representables, por lo que todas las coordenadas que se escribirán en la capa FileGDB deben estar dentro del rectángulo.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | *p1* y *p2* no forman un rectángulo válido no vacío: *p1* o *p2* está vacío. Las banderas 'HasZ' de *p1* no son iguales a la bandera 'HasZ' de *p2* Las banderas 'HasM' de *p1* no son iguales a la bandera 'HasM' de *p2* La coordenada 'X' de *p1* es igual a la coordenada 'X' de *p2* La coordenada 'Y' de *p1* es igual a la coordenada 'Y' de *p2* La coordenada 'Z' de *p1* es igual a la coordenada 'Z' de *p2* La coordenada 'M' de *p1* es igual a la coordenada 'M' de *p2* Cualquier coordenada es NaN o infinito. |

### Ver también

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


