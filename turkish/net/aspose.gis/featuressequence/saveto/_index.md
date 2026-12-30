---
title: "FeaturesSequence.SaveTo"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FeaturesSequence yöntemi. Özellikler dizisini katmana kaydeder"
type: docs
weight: 50
url: /tr/net/aspose.gis/featuressequence/saveto/
---
## SaveTo(string, FileDriver) {#saveto_2}

Özellik dizisini katmana kaydeder.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| destinationPath | String | Çıktı katmanının yolu. |
| destinationDriver | FileDriver | Çıktı katmanı için format sürücüsü. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Herhangi bir argüman `null`dır. |
| [GisException](../../gisexception/) | Özelliği dosyaya okuma veya yazma hatası. |
| IOException | Bir G/Ç hatası oluştu. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Özelliklerin geometrisinin kaynak uzamsal referans sisteminden hedef uzamsal referans sistemine dönüşümü başarısız oldu. |

### Ayrıca Bakınız

* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver) {#saveto}

Özellik dizisini katmana kaydeder.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| destinationPath | AbstractPath | Çıktı katmanının yolu. |
| destinationDriver | FileDriver | Çıktı katmanı için format sürücüsü. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| [GisException](../../gisexception/) | Özelliği dosyaya okuma veya yazma hatası. |
| IOException | Bir G/Ç hatası oluştu. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Özelliklerin geometrisinin kaynak uzamsal referans sisteminden hedef uzamsal referans sistemine dönüşümü başarısız oldu. |

### Ayrıca Bakınız

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(string, FileDriver, SavingOptions) {#saveto_3}

Özellik dizisini katmana kaydeder.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver, SavingOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| destinationPath | String | Çıktı katmanının yolu. |
| destinationDriver | FileDriver | Çıktı katmanı için format sürücüsü. |
| seçenekler | SavingOptions | Kaydetme prosedürü için seçenekler. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| [GisException](../../gisexception/) | Özelliği dosyaya okuma veya yazma hatası. |
| IOException | Bir G/Ç hatası oluştu. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Özelliklerin geometrisinin kaynak uzamsal referans sisteminden hedef uzamsal referans sistemine dönüşümü başarısız oldu. |
| NotSupportedException | *options* içinde belirtilen uzamsal referans sistemi *destinationDriver* tarafından desteklenmiyor. |

### Ayrıca Bakınız

* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver, SavingOptions) {#saveto_1}

Özellik dizisini katmana kaydeder.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver, 
    SavingOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| destinationPath | AbstractPath | Çıktı katmanının yolu. |
| destinationDriver | FileDriver | Çıktı katmanı için format sürücüsü. |
| seçenekler | SavingOptions | Kaydetme prosedürü için seçenekler. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| [GisException](../../gisexception/) | Özelliği dosyaya okuma veya yazma hatası. |
| IOException | Bir G/Ç hatası oluştu. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Özelliklerin geometrisinin kaynak uzamsal referans sisteminden hedef uzamsal referans sistemine dönüşümü başarısız oldu. |
| NotSupportedException | *options* içinde belirtilen uzamsal referans sistemi *destinationDriver* tarafından desteklenmiyor. |

### Ayrıca Bakınız

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


