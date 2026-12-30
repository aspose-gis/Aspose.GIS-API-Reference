---
title: "VectorLayer.Convert"
second_title: "Aspose.GIS for .NET API Referansı"
description: "VectorLayer yöntemi. Bir katmanı farklı bir biçime dönüştürür."
type: docs
weight: 220
url: /tr/net/aspose.gis/vectorlayer/convert/
---
## Convert(string, FileDriver, string, FileDriver) {#convert_2}

Bir katmanı farklı bir formata dönüştür.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sourcePath | String | Dönüştürülecek katmanın yolu. |
| sourceDriver | FileDriver | Kaynak katman için format sürücüsü. |
| destinationPath | String | Dönüşüm sonucu oluşturulacak katmanın yolu. |
| destinationDriver | FileDriver | Hedef katman için format sürücüsü. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yollardan biri `null`. |

### Ayrıca Bakınız

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver) {#convert}

Bir katmanı farklı bir formata dönüştür.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sourcePath | AbstractPath | Dönüştürülecek katmanın yolu. |
| sourceDriver | FileDriver | Kaynak katman için format sürücüsü. |
| destinationPath | AbstractPath | Dönüşüm sonucu oluşturulacak katmanın yolu. |
| destinationDriver | FileDriver | Hedef katman için format sürücüsü. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yollardan biri `null`. |

### Ayrıca Bakınız

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(string, FileDriver, string, FileDriver, ConversionOptions) {#convert_3}

Bir katmanı farklı bir formata dönüştür.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver, ConversionOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sourcePath | String | Dönüştürülecek katmanın yolu. |
| sourceDriver | FileDriver | Kaynak katman için format sürücüsü. |
| destinationPath | String | Dönüşüm sonucu oluşturulacak katmanın yolu. |
| destinationDriver | FileDriver | Hedef katman için format sürücüsü. |
| seçenekler | ConversionOptions | Dönüştürme prosedürü için seçenekler. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yollardan biri `null`. |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| [GisException](../../gisexception/) | Özelliği dosyaya okuma veya yazma hatası. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | *options* içinde belirtilen uzamsal referans sistemi *destinationDriver* tarafından desteklenmiyor. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Özelliklerin geometrisinin kaynak uzamsal referans sisteminden hedef uzamsal referans sistemine dönüşümü başarısız oldu. |

### Ayrıca Bakınız

* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) {#convert_1}

Bir katmanı farklı bir formata dönüştür.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver, ConversionOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sourcePath | AbstractPath | Dönüştürülecek katmanın yolu. |
| sourceDriver | FileDriver | Kaynak katman için format sürücüsü. |
| destinationPath | AbstractPath | Dönüşüm sonucu oluşturulacak katmanın yolu. |
| destinationDriver | FileDriver | Hedef katman için format sürücüsü. |
| seçenekler | ConversionOptions | Dönüştürme prosedürü için seçenekler. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yollardan biri `null`. |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| [GisException](../../gisexception/) | Özelliği dosyaya okuma veya yazma hatası. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | *options* içinde belirtilen uzamsal referans sistemi *destinationDriver* tarafından desteklenmiyor. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Özelliklerin geometrisinin kaynak uzamsal referans sisteminden hedef uzamsal referans sistemine dönüşümü başarısız oldu. |

### Ayrıca Bakınız

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


