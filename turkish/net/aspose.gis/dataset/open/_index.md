---
title: "Dataset.Open"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Dataset yöntemi. Veri kümesini açar"
type: docs
weight: 20
url: /tr/net/aspose.gis/dataset/open/
---
## Open(string, FileDriver) {#open_3}

Veri kümesini açar.

```csharp
public static Dataset Open(string path, FileDriver driver)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Veri kümesinin yolu. |
| sürücü | FileDriver | Kullanılacak sürücü. |

### Dönüş Değeri

Bir örnek [`Dataset`](../).

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver) {#open}

Veri kümesini açar.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Veri kümesinin yolu. |
| sürücü | FileDriver | Kullanılacak sürücü. |

### Dönüş Değeri

Bir örnek [`Dataset`](../).

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(string, FileDriver, DriverOptions) {#open_4}

Veri kümesini açar.

```csharp
public static Dataset Open(string path, FileDriver driver, DriverOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Veri kümesinin yolu. |
| sürücü | FileDriver | Kullanılacak sürücü. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir örnek [`Dataset`](../).

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver, DriverOptions) {#open_1}

Veri kümesini açar.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Veri kümesinin yolu. |
| sürücü | FileDriver | Kullanılacak sürücü. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir örnek [`Dataset`](../).

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(IDbConnection, DatabaseDriver) {#open_2}

Veri kümesini açar.

```csharp
public static Dataset Open(IDbConnection connection, DatabaseDriver driver)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| bağlantı | IDbConnection | Veritabanına açılmış bağlantı. |
| sürücü | DatabaseDriver | Kullanılacak sürücü. |

### Dönüş Değeri

Bir örnek [`Dataset`](../).

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| ArgumentNullException | Yol `null`. |
| [GisException](../../gisexception/) | Veri seti okunurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [DatabaseDriver](../../databasedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


