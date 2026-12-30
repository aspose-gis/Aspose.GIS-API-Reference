---
title: "VectorLayer.Create"
second_title: "Aspose.GIS for .NET API Referansı"
description: "VectorLayer yöntemi. Katmanı oluşturur ve yeni özellikler eklemek için açar"
type: docs
weight: 10
url: /tr/net/aspose.gis/vectorlayer/create/
---
## Create(string, FileDriver) {#create_4}

Katmanı oluşturur ve yeni özellikler eklemek için açar.

```csharp
public static VectorLayer Create(string path, FileDriver driver)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| sürücü | FileDriver | Kullanılacak sürücü. |

### Dönüş Değeri

Yalnızca yazılabilir bir katman.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| [GisException](../../gisexception/) | Özelliği dosyaya yazarken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_5}

Katmanı oluşturur ve yeni özellikler eklemek için açar.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| sürücü | FileDriver | Kullanılacak sürücü. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Yalnızca yazılabilir bir katman.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| [GisException](../../gisexception/) | Özelliği dosyaya yazarken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

Katmanı oluşturur ve yeni özellikler eklemek için açar.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| sürücü | FileDriver | Kullanılacak sürücü. |

### Dönüş Değeri

Yalnızca yazılabilir bir katman.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| [GisException](../../gisexception/) | Özelliği dosyaya yazarken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

Katmanı oluşturur ve yeni özellikler eklemek için açar.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| sürücü | FileDriver | Kullanılacak sürücü. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Yalnızca yazılabilir bir katman.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| [GisException](../../gisexception/) | Özelliği dosyaya yazarken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, SpatialReferenceSystem) {#create_7}

Katmanı oluşturur ve ekleme için açar.

```csharp
public static VectorLayer Create(string path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| sürücü | FileDriver | Kullanılacak sürücü. |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Bir [`VectorLayer`](../) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Özelliği dosyaya okuma veya yazma hatası. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü, mekansal referans sistemini desteklemiyor. Mekansal referans sisteminin desteklenip desteklenmediğini kontrol etmek için [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) kullanın. |

### Ayrıca Bakınız

* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, SpatialReferenceSystem) {#create_3}

Katmanı oluşturur ve ekleme için açar.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| sürücü | FileDriver | Kullanılacak sürücü. |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Bir [`VectorLayer`](../) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Özelliği dosyaya okuma veya yazma hatası. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü, mekansal referans sistemini desteklemiyor. Mekansal referans sisteminin desteklenip desteklenmediğini kontrol etmek için [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) kullanın. |

### Ayrıca Bakınız

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_6}

Katmanı oluşturur ve ekleme için açar.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| sürücü | FileDriver | Kullanılacak sürücü. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Bir [`VectorLayer`](../) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| [GisException](../../gisexception/) | Özelliği dosyaya okuma veya yazma hatası. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü, mekansal referans sistemini desteklemiyor. Mekansal referans sisteminin desteklenip desteklenmediğini kontrol etmek için [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) kullanın. |

### Ayrıca Bakınız

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_2}

Katmanı oluşturur ve ekleme için açar.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| sürücü | FileDriver | Kullanılacak sürücü. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Bir [`VectorLayer`](../) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| [GisException](../../gisexception/) | Özelliği dosyaya okuma veya yazma hatası. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü, mekansal referans sistemini desteklemiyor. Mekansal referans sisteminin desteklenip desteklenmediğini kontrol etmek için [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) kullanın. |

### Ayrıca Bakınız

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


