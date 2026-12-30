---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FileGdbCoordinatePrecisionGrid yöntemi. Bir dikdörtgen içindeki tüm değerlerin temsil edilebilir olmasını sağlayan yeni bir FileGdbCoordinatePrecisionGrid oluşturur"
type: docs
weight: 20
url: /tr/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

`FileGdbCoordinatePrecisionGrid` oluşturur, böylece bir dikdörtgen içindeki tüm değerler temsil edilebilir.

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| p1 | IPoint | Dikdörtgenin bir köşesi. |
| p2 | IPoint | Dikdörtgenin karşı köşesi. *p1* ile aynı boyutlarda olmalıdır. |

### Dönüş Değeri

Dikdörtgen içindeki tüm değerlerin temsil edilebilir olmasını sağlayan `FileGdbCoordinatePrecisionGrid`. Dikdörtgen dışındaki değerler temsil edilemez, bu yüzden FileGDB katmanına yazılacak tüm koordinatlar dikdörtgen içinde olmalıdır.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | *p1* ve *p2* geçerli, boş olmayan bir dikdörtgen oluşturmaz: *p1* veya *p2* boş. 'HasZ' bayrağı *p1*'de 'HasZ' bayrağı *p2*'de eşit değil.'HasM' bayrağı *p1*'de 'HasM' bayrağı *p2*'de eşit değil.'X' koordinatı *p1*'de 'X' koordinatı *p2*'de eşittir.'Y' koordinatı *p1*'de 'Y' koordinatı *p2*'de eşittir.'Z' koordinatı *p1*'de 'Z' koordinatı *p2*'de eşittir.'M' koordinatı *p1*'de 'M' koordinatı *p2*'de eşittir. Herhangi bir koordinat NaN veya sonsuzdur. |

### Ayrıca Bakınız

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


