---
title: "DriverOptions.LinearizationTolerance"
second_title: "Aspose.GIS for .NET API Referansı"
description: "DriverOptions özelliği. Eğri geometrileri doğrusal hâle getirmek için kullanılacak bir tolerans."
type: docs
weight: 50
url: /tr/net/aspose.gis/driveroptions/linearizationtolerance/
---
## DriverOptions.LinearizationTolerance property

Eğri geometrileri doğrusal hale getirmek için kullanılacak bir tolerans.

```csharp
public double LinearizationTolerance { get; set; }
```

### Property Value

Geometriler eklenmeden önce [`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/) fonksiyonuna geçirilecek tolerans.

## Açıklamalar

This is a creation options - it does not affect opening. If driver does not support non-linear geometries they are automatically linearized. This property specifies an argument to the [`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/) method that is used for linearization.

### Ayrıca Bakınız

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)


