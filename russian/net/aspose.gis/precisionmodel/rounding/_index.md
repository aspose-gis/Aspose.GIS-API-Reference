---
title: "PrecisionModel.Rounding"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод PrecisionModel. Возвращает модель точности округления. Согласно модели точности округления только ограниченное количество цифр является значимым"
type: docs
weight: 20
url: /ru/net/aspose.gis/precisionmodel/rounding/
---
## PrecisionModel.Rounding method

Возвращает модель точности с округлением. Согласно модели точности с округлением только ограниченное количество цифр является значимым.

```csharp
public static PrecisionModel Rounding(int significantDigits)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| significantDigits | Int32 | Количество значимых цифр. |

### Возвращаемое значение

Модель точности округления.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Количество значимых цифр меньше 0 или больше 15. |

## Примечания

При применении к координате используется следующий код для уменьшения точности:

```csharp
double rounded = Math.Round(value, significantDigits);
```

### См. также

* class [PrecisionModel](../)
* namespace [Aspose.Gis](../../precisionmodel/)
* assembly [Aspose.GIS](../../../)


