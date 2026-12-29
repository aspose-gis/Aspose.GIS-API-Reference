---
title: "Класс MultiStreamPath"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.MultiStreamPath. Этот класс работает с форматами, содержащими несколько файлов."
type: docs
weight: 3430
url: /ru/net/aspose.gis/multistreampath/
---
## MultiStreamPath class

Этот класс работает с форматами, содержащими несколько файлов.

```csharp
public class MultiStreamPath : AbstractPath, IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MultiStreamPath](multistreampath/)(string, Dictionary&lt;string, Stream&gt;) | Создайте экземпляр `MultiStreamPath`. |

## Свойства

| Имя | Описание |
| --- | --- |
| override [Location](../../aspose.gis/multistreampath/location/) { get; } | Получает строковое представление местоположения этого `AbstractPath`. |
| override [Separator](../../aspose.gis/multistreampath/separator/) { get; } | Получает символ-разделитель, используемый для разделения уровней каталогов в строке [`Location`](./location/). |
| [StreamSet](../../aspose.gis/multistreampath/streamset/) { get; } | Набор реальных потоков, сопоставленных с именами файлов. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Объединяет этот [`AbstractPath`](../abstractpath/) с указанными компонентами пути. |
| override [Delete](../../aspose.gis/multistreampath/delete/)() | Удаляет файл, на который указывает этот путь. |
| [Dispose](../../aspose.gis/multistreampath/dispose/)() | Уничтожает объект и его содержимое. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Возвращает расширение этого [`AbstractPath`](../abstractpath/). |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Возвращает имя файла и расширение этого [`AbstractPath`](../abstractpath/). |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Возвращает имя файла этого [`AbstractPath`](../abstractpath/) без расширения. |
| override [IsFile](../../aspose.gis/multistreampath/isfile/)() | Получает значение, указывающее, указывает ли этот путь на существующий файл, который можно открыть для чтения. |
| override [ListDirectory](../../aspose.gis/multistreampath/listdirectory/)() | Возвращает пути, расположенные внутри этого `AbstractPath`, если это каталог. |
| override [Open](../../aspose.gis/multistreampath/open/)(FileAccess) | Абстрагирует набор открытых потоковых многофайловых форматов, предоставляя путь для доступа к данным. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Возвращает новый [`AbstractPath`](../abstractpath/) с изменённым расширением файла на указанное значение. |

### См. также

* class [AbstractPath](../abstractpath/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


