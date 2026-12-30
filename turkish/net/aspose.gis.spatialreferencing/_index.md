---
title: "Aspose.Gis.SpatialReferencing"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.SpatialReferencing ad alanı, mekânsal referanslar ve koordinat referans sistemleriyle çalışmak için sınıflar sağlar."
type: docs
weight: 750
url: /tr/net/aspose.gis.spatialreferencing/
---
`Aspose.Gis.SpatialReferencing` ad alanı, mekânsal referanslarla (koordinat referans sistemleri) çalışmak için sınıflar sağlar.

## Sınıflar

| Sınıf | Açıklama |
| --- | --- |
| [Axis](./axis/) | Bir eksen, SRS'nin bir boyutunu tanımlar. |
| [BursaWolfParameters](./bursawolfparameters/) | Başka bir datum'a dönüştürmek için Bursa-Wolf formülünün parametrelerini içeren sınıf. |
| [CompoundSpatialReferenceSystem](./compoundspatialreferencesystem/) | Bileşik SRS, iki temel SRS'yi birleştirir; bunların hiçbiri bileşik olamaz. |
| [Ellipsoid](./ellipsoid/) | Elipsoit, dünyayı yaklaşık olarak temsil eden bir elipsoidi temsil eder. |
| [GeocentricSpatialReferenceSystem](./geocentricspatialreferencesystem/) | Geocentric SRS, dünya merkezinde bir başlangıç noktasına sahip 3 boyutlu Kartezyen SRS'dir. |
| [GeocentricSpatialReferenceSystemParameters](./geocentricspatialreferencesystemparameters/) | Geocentric SRS oluşturmak için parametreler. Parametrelerin makul varsayılanları vardır, bu yüzden sadece bazılarının değerini atamanız gerekir. Herhangi bir parametreye `null` atarsanız, varsayılan bir değer kullanılacaktır. |
| [GeographicDatum](./geographicdatum/) | Coğrafi datum, uzunluk ve enlemi dünyadaki belirli bir konumla ilişkilendirir. |
| [GeographicSpatialReferenceSystem](./geographicspatialreferencesystem/) | Coğrafi SRS, uzunluk ve enlem temelli bir SRS'dir. Coğrafi SRS iki boyutlu ya da üç boyutlu olabilir. Coğrafi SRS üç boyutluysa, aslında iki boyutlu SRS ve dikey SRS'den oluşan bir bileşik SRS'dir. |
| [GeographicSpatialReferenceSystemParameters](./geographicspatialreferencesystemparameters/) | Coğrafi SRS oluşturmak için parametreler. Parametrelerin makul varsayılanları vardır, bu yüzden sadece bazılarının değerini atamanız gerekir. Herhangi bir parametreye `null` atarsanız, varsayılan bir değer kullanılacaktır. |
| [IdentifiableObject](./identifiableobject/) | EPSG kodu ve adı olabilecek bir nesneyi temsil eder. |
| [Identifier](./identifier/) | Bir tanımlayıcıyı temsil eder - bir nesnenin dış tanımına referans. WKT'den bir SRS oluşturursanız, [`Identifier`](../aspose.gis.spatialreferencing/identifier/) "AUTHORITY" anahtar kelimesine karşılık gelir. |
| [LocalDatum](./localdatum/) | Yerel mekânsal referans sistemindeki ölçümler için kullanılan yöntemi gösterir. |
| [LocalSpatialReferenceSystem](./localspatialreferencesystem/) | Yerel SRS, dünyaya değil, belirli bir nesneye ilişkin koordinatları içerir. |
| [PrimeMeridian](./primemeridian/) | PrimeMeridian, uzunluğun 0 olarak tanımlandığı bir meridyeni temsil eder. |
| [ProjectedSpatialReferenceSystem](./projectedspatialreferencesystem/) | Projeksiyonlu SRS, coğrafi SRS'ye bir projeksiyon uygulanmasının sonucudur. Projeksiyonlu SRS iki boyutlu ya da üç boyutlu olabilir. Projeksiyonlu SRS üç boyutluysa, aslında iki boyutlu projeksiyonlu SRS ve bir boyutlu dikey SRS'den oluşan bir bileşik SRS'dir. |
| [ProjectedSpatialReferenceSystemParameters](./projectedspatialreferencesystemparameters/) | Projeksiyonlu SRS oluşturmak için parametreler. Bazı parametrelerin varsayılanları vardır. Bazı parametrelerin makul varsayılanları vardır, bu yüzden sadece onlara değer atamanıza gerek yoktur. Bu parametrelere `null` atarsanız, varsayılan bir değer kullanılacaktır. [`ProjectionMethodName`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) ve [`Base`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) varsayılan değere sahip değildir - bu özelliklere `null` olmayan bir değer atamanız gerekir. |
| [Projection](./projection/) | Parametreleri olan bir projeksiyon yöntemini temsil eder; (uzunluk, enlem) değerlerini (x, y)'ye dönüştürür. |
| [SpatialReferenceSystem](./spatialreferencesystem/) | Mekânsal referans sistemi, koordinatları Dünya üzerindeki yerlere eşler. Farklı SRS türleri vardır, bkz. [`Type`](../aspose.gis.spatialreferencing/spatialreferencesystem/type/). Ayrıca, SRS tipi Coğrafi ya da Projeksiyonlu ise, SRS bileşik ya da tek olabilir, bkz. [`IsCompound`](../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/). |
| [SpatialReferenceSystemTransformation](./spatialreferencesystemtransformation/) | Mekânsal referans sistemi dönüşümü, geometrileri kaynak mekânsal referans sisteminden hedef mekânsal referans sistemine dönüştürür. |
| [TransformationException](./transformationexception/) | Koordinat dönüşümü sırasında veya dönüşüm oluşturulması sırasında bir hata meydana geldiğinde dönüşüm istisnası atılır. |
| [Unit](./unit/) | Ölçü birimini temsil eder. |
| [VerticalDatum](./verticaldatum/) | Dikey ölçümler için kullanılan yöntemi gösterir. |
| [VerticalSpatialReferenceSystem](./verticalspatialreferencesystem/) | Dikey SRS, yükseklik koordinatlarını tanımlayan tek boyutlu bir SRS'dir. |
## Numaralandırma

| Numaralandırma | Açıklama |
| --- | --- |
| [AxisDirection](./axisdirection/) | Eksen yönü, eksenin işaret ettiği yönü tanımlar. |
| [GeocentricAxisesOrder](./geocentricaxisesorder/) | Geocentrik SRS'deki eksenlerin sırasını temsil eder. |
| [GeographicAxisesOrder](./geographicaxisesorder/) | Coğrafi SRS'deki eksenlerin sırasını temsil eder. |
| [ParameterType](./parametertype/) | [`Projection`](../aspose.gis.spatialreferencing/projection/) içindeki parametrenin tipini belirler. |
| [ProjectedAxisesOrder](./projectedaxisesorder/) | Coğrafi SRS'deki eksenlerin sırasını temsil eder. |
| [SpatialReferenceSystemType](./spatialreferencesystemtype/) | Coğrafi referans sisteminin tipini temsil eder. |


