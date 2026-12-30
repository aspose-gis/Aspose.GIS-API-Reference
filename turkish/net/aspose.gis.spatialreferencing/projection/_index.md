---
title: "Sınıf Projection"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing.Projection sınıfı. Boylam ve enlemi x y'ye dönüştüren parametrelerle bir projeksiyon yöntemini temsil eder"
type: docs
weight: 4690
url: /tr/net/aspose.gis.spatialreferencing/projection/
---
## Projection class

Parametreleri olan bir projeksiyon yöntemini temsil eder; (uzunluk, enlem) değerlerini (x, y)'ye dönüştürür.

```csharp
public class Projection : IdentifiableObject
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [AngularParametersUnit](../../aspose.gis.spatialreferencing/projection/angularparametersunit/) { get; } | Açısal parametreler için kullanılan birim. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Eğer bu nesnenin tanımlayıcısı EPSG tanımlayıcısı ise kodunu döndürür. Aksi takdirde -1 döndürür. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bu tanımlanabilir nesnenin tanımlayıcısı. |
| [LinearParametersUnit](../../aspose.gis.spatialreferencing/projection/linearparametersunit/) { get; } | Doğrusal parametreler için kullanılan birim. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Bu nesnenin adı. |
| [ParametersNames](../../aspose.gis.spatialreferencing/projection/parametersnames/) { get; } | Bu projeksiyona verilen parametre adlarının sayılabilir bir koleksiyonunu alır |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [GetParameterValue](../../aspose.gis.spatialreferencing/projection/getparametervalue/)(string, ParameterType) | Bu projeksiyonun belirtilen adındaki parametreyi alır. |
| [IsEquivalent](../../aspose.gis.spatialreferencing/projection/isequivalent/)(Projection) | İki projeksiyonun eşdeğer olup olmadığını belirler. Eşdeğer projeksiyonlar (boylam, enlem) koordinatlarını aynı şekilde (x, y) koordinatlarına dönüştürür. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| [TryGetParameterValue](../../aspose.gis.spatialreferencing/projection/trygetparametervalue/)(string, ParameterType) | Bu projeksiyonun belirtilen adındaki parametreyi alır. Böyle bir parametre yoksa - `null` döndürür. |

### Ayrıca Bakınız

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


