---
title: "Sınıf ProjectedSpatialReferenceSystemParameters"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystemParameters sınıfı. Projected SRS oluşturmak için parametreler. Bazı parametrelerin varsayılanları vardır. Bazı parametrelerin makul varsayılanları vardır, bu yüzden yalnızca onları atamanıza gerek yoktur. Bu parametrelere `null` atarsanız, varsayılan bir değer kullanılacaktır. ProjectionMethodName ve Base varsayılan değere sahip değildir; bu özelliklere `null` olmayan bir değer atamanız gerekir."
type: docs
weight: 4680
url: /tr/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/
---
## ProjectedSpatialReferenceSystemParameters class

Projected SRS oluşturmak için parametreler. Bazı parametrelerin varsayılanları vardır. Bazı parametrelerin makul varsayılanları vardır, bu yüzden yalnızca onları atamanıza gerek yoktur. Bu parametrelere `null` atarsanız, varsayılan bir değer kullanılacaktır. [`ProjectionMethodName`](./projectionmethodname/) ve [`Base`](./base/) varsayılan değere sahip değildir - bu özelliklere `null` olmayan bir değer atamanız gerekir.

```csharp
public class ProjectedSpatialReferenceSystemParameters
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [ProjectedSpatialReferenceSystemParameters](projectedspatialreferencesystemparameters/)() | Yeni bir örnek oluşturur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/axisesorder/) { get; set; } | Eksenlerin sırası. Varsayılan olarak XY. |
| [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) { get; set; } | Temel coğrafi SRS (projeksiyonun uygulandığı SRS). Geçerli bir SRS oluşturmak için bu özelliği `null` olmayan bir değere MUTLAKA ayarlamalısınız, bu özelliğin varsayılanı yoktur. |
| [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/linearunit/) { get; set; } | Bu SRS'de kullanılacak birimler. Varsayılan [`Meter`](../unit/meter/) dir. |
| [Name](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/name/) { get; set; } | Projected SRS'nin adı. Varsayılan "Unnamed". |
| [ProjectionMethodIdentifier](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodidentifier/) { get; set; } | Projeksiyon yönteminin tanımlayıcısı. Varsayılan bir değer yoktur, bu parametreyi `null` olmayan bir değere ayarlayabilirsiniz, eğer projeksiyona bir tanımlayıcı eklemek istiyorsanız. Bunu yaparsanız, tanımlayıcının tutarlı bir projeksiyon yöntemi adıyla eşleştiğinden emin olmanız size kalmıştır (projeksiyon yöntemi adı, bu özelliği ayarladığınızda değişmez). |
| [ProjectionMethodName](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) { get; set; } | Projeksiyon yönteminin adı. Varsayılan bir değer yoktur ve bu parametreyi `null` olmayan bir değere AYARLAMALISINIZ, çünkü projeksiyon adı olmayan bir projected SRS işe yaramaz. |
| [XAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/xaxis/) { get; set; } | X (yatay) boyutunu tanımlayan eksen. Varsayılan olarak doğuya yönlü eksen. |
| [YAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/yaxis/) { get; set; } | Y (dikey) boyutunu tanımlayan eksen. Varsayılan olarak kuzeye yönlü eksen. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [AddProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/)(string, double) | Bu SRS'ye projeksiyon parametresi ekler. Aynı isimde bir parametre zaten eklenmişse - günceller. |
| [GetProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/getprojectionparameter/)(string) | Belirtilen isimdeki projeksiyon parametresini alır. |

### Ayrıca Bakınız

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


