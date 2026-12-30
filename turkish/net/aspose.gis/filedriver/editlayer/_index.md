---
title: "FileDriver.EditLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FileDriver yöntemi. Bir katmanı düzenleme için açar"
type: docs
weight: 70
url: /tr/net/aspose.gis/filedriver/editlayer/
---
## EditLayer(string, DriverOptions) {#editlayer_1}

Bir katmanı düzenleme için açar.

```csharp
public VectorLayer EditLayer(string path, DriverOptions options = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`VectorLayer`](../../vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Dosyadan özelliği okurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, DriverOptions) {#editlayer}

Bir katmanı düzenleme için açar.

```csharp
public virtual VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`VectorLayer`](../../vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Dosyadan özelliği okurken hata oluştu. |
| NotSupportedException | Sürücü katmanları düzenleyemez. |
| IOException | Bir G/Ç hatası oluştu. |

## Açıklamalar

Sürücü, tüm özellikleri içeren bir iç katman oluşturur. Ancak RAM yerine disk alanı kullanma seçeneğimiz vardır. Kaynakların daha optimal kullanımı için sürücüler mevcuttur (belirli sürücü belgelerine bakın). Ayrıca sürücü, katmanları oluşturup açabiliyorsa bir katmanı düzenleyebilir.

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


