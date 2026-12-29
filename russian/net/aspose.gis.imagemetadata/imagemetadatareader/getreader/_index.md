---
title: "ImageMetadataReader.GetReader"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод ImageMetadataReader. Создаёт экземпляр считывателя для тегов EXIF"
type: docs
weight: 10
url: /ru/net/aspose.gis.imagemetadata/imagemetadatareader/getreader/
---
## GetReader(string) {#getreader_1}

Создаёт экземпляр считывателя для тегов EXIF

```csharp
public static ImageMetadataReader GetReader(string fileName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Полное имя файла изображения. |

### Возвращаемое значение

Экземпляр считывателя метаданных

## Примечания

Файл изображения будет заблокирован от изменений до выполнения Dispose считывателя.

### См. также

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)

---

## GetReader(Stream) {#getreader}

Создаёт экземпляр считывателя для тегов EXIF

```csharp
public static ImageMetadataReader GetReader(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | Stream | Поток источника данных изображения |

### Возвращаемое значение

Экземпляр считывателя метаданных

## Примечания

Важно не закрывать поток источника до выполнения Dispose считывателя.

### См. также

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)


