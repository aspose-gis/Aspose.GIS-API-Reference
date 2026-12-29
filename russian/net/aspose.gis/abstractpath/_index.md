---
title: "Класс AbstractPath"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.AbstractPath. AbstractPath — базовый класс для классов, которые указывают уникальное местоположение в среде, похожей на файловую систему, такой как локальная файловая система, удалённое файловое хранилище или ZIP‑архив, среди прочего."
type: docs
weight: 10
url: /ru/net/aspose.gis/abstractpath/
---
## AbstractPath class

`AbstractPath` — базовый класс для классов, которые указывают уникальное расположение в среде, похожей на файловую систему, такой как локальная файловая система, удалённое файловое хранилище или ZIP‑архив, среди прочего.

```csharp
public abstract class AbstractPath
```

## Свойства

| Имя | Описание |
| --- | --- |
| abstract [Location](../../aspose.gis/abstractpath/location/) { get; } | Получает строковое представление местоположения этого `AbstractPath`. |
| abstract [Separator](../../aspose.gis/abstractpath/separator/) { get; } | Получает символ-разделитель, используемый для разделения уровней каталогов в строке [`Location`](./location/). |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromLocalPath](../../aspose.gis/abstractpath/fromlocalpath/)(string) | Создаёт `AbstractPath`, представляющий местоположение в локальной файловой системе. |
| static [FromStream](../../aspose.gis/abstractpath/fromstream/)(Stream) | Создаёт `AbstractPath` из потока. |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Объединяет этот `AbstractPath` с указанными компонентами пути. |
| abstract [Delete](../../aspose.gis/abstractpath/delete/)() | Удаляет файл, на который указывает этот путь. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Возвращает расширение этого `AbstractPath`. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Возвращает имя файла и расширение этого `AbstractPath`. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Возвращает имя файла этого `AbstractPath` без расширения. |
| abstract [IsFile](../../aspose.gis/abstractpath/isfile/)() | Получает значение, указывающее, указывает ли этот путь на существующий файл, который можно открыть для чтения. |
| abstract [ListDirectory](../../aspose.gis/abstractpath/listdirectory/)() | Возвращает пути, расположенные внутри этого `AbstractPath`, если это каталог. |
| abstract [Open](../../aspose.gis/abstractpath/open/)(FileAccess) | Открывает этот `AbstractPath` как файл. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Возвращает новый `AbstractPath` с изменённым расширением файла на указанное значение. |

## Примечания

`AbstractPath` может указывать местоположение в локальной файловой системе, в удалённой файловой системе или во внешнем хранилище, таком как Azure Blob Storage, и т.д. Это местоположение может указывать на существующие или несуществующие объекты, похожие на файлы, объекты, похожие на каталоги, либо иметь любое другое значение, разумное для соответствующей среды. Например, наследник `AbstractPath`, представляющий местоположение в локальной файловой системе, может указывать на существующий файл, каталог или на место в файловой системе, которое ещё не создано. Чтобы сделать новое файлово‑подобное хранилище доступным для `Aspose.GIS`, следует наследовать этот класс и реализовать его абстрактные методы.

### См. также

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


