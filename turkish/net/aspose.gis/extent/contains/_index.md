---
title: "Extent.Contains"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Extent yöntemi. Bu kapsamın, argümanlarla tanımlanan bir koordinatı içerip içermediğini belirler"
type: docs
weight: 120
url: /tr/net/aspose.gis/extent/contains/
---
## Contains(double, double) {#contains_2}

Bu kapsamın, argümanlar tarafından tanımlanan bir koordinatı içerip içermediğini belirler.

```csharp
public bool Contains(double x, double y)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| x | Double | Koordinatın X'i. |
| y | Double | Koordinatın Y'si. |

### Dönüş Değeri

Koordinatın sınırlayıcı kutunun içinde olup olmadığını gösteren değer.

## Açıklamalar

Bu [`Extent`](../) sınırlarında bulunan koordinatlar, bu [`Extent`](../) tarafından içerildiği kabul edilir.

### Ayrıca Bakınız

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(Extent) {#contains}

Bu kapsamın argümanı içerip içermediğini belirler.

```csharp
public bool Contains(Extent extent)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kapsam | Kapsam | Başka bir extent. |

### Dönüş Değeri

Bu kapsamın argümanı içerip içermediğini gösteren değer.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) bu extent'in ve argümanın her ikisi de `null` değildir ve birbirine eşit değildir. |

## Açıklamalar

Bu [`Extent`](../) sınırlarında bulunan koordinatlar, bu [`Extent`](../) tarafından içerildiği kabul edilir. Bu nedenle, eşit kapsamlar birbirini içerdiği kabul edilir.

### Ayrıca Bakınız

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(IGeometry) {#contains_1}

Bu kapsamın argümanı içerip içermediğini belirler.

```csharp
public bool Contains(IGeometry geometry)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| geometri | IGeometry | İçerme testi için bir geometri. |

### Dönüş Değeri

Bu kapsamın argümanı içerip içermediğini gösteren değer.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) bu extent'in ve argümanın her ikisi de `null` değildir ve birbirine eşit değildir. |

## Açıklamalar

Bu [`Extent`](../) sınırlarında bulunan koordinatlar, bu [`Extent`](../) tarafından içerildiği kabul edilir.

### Ayrıca Bakınız

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


