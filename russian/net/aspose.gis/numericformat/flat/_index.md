---
title: "NumericFormat.Flat"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод NumericFormat. Преобразует число в текст фиксированной точки без научной нотации."
type: docs
weight: 20
url: /ru/net/aspose.gis/numericformat/flat/
---
## NumericFormat.Flat method

Преобразует число в фиксированное представление без экспоненциальной нотации.

```csharp
public static NumericFormat Flat(int significantDigits)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| significantDigits | Int32 | Количество значимых цифр. Максимальная доступная точность — "308". |

### Возвращаемое значение

Спецификатор округления точности.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Количество значимых цифр меньше 0 или больше 308. |

## Примечания

Внутренний код генерирует строковые представления чисел для WKT с помощью: coordinate.ToString("0.##..", CultureInfo.InvariantCulture) decision.

### См. также

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


