---
title: "VectorLayer.Convert"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode VectorLayer. Mengonversi lapisan ke format yang berbeda."
type: docs
weight: 220
url: /id/net/aspose.gis/vectorlayer/convert/
---
## Convert(string, FileDriver, string, FileDriver) {#convert_2}

Mengonversi lapisan ke format yang berbeda.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| sourcePath | String | Jalur ke lapisan yang akan dikonversi. |
| sourceDriver | FileDriver | Driver format untuk lapisan sumber. |
| destinationPath | String | Jalur ke lapisan yang akan dibuat sebagai hasil konversi. |
| destinationDriver | FileDriver | Driver format untuk lapisan tujuan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Salah satu jalur bernilai `null`. |

### Lihat Juga

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver) {#convert}

Mengonversi lapisan ke format yang berbeda.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| sourcePath | AbstractPath | Jalur ke lapisan yang akan dikonversi. |
| sourceDriver | FileDriver | Driver format untuk lapisan sumber. |
| destinationPath | AbstractPath | Jalur ke lapisan yang akan dibuat sebagai hasil konversi. |
| destinationDriver | FileDriver | Driver format untuk lapisan tujuan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Salah satu jalur bernilai `null`. |

### Lihat Juga

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(string, FileDriver, string, FileDriver, ConversionOptions) {#convert_3}

Mengonversi lapisan ke format yang berbeda.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver, ConversionOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| sourcePath | String | Jalur ke lapisan yang akan dikonversi. |
| sourceDriver | FileDriver | Driver format untuk lapisan sumber. |
| destinationPath | String | Jalur ke lapisan yang akan dibuat sebagai hasil konversi. |
| destinationDriver | FileDriver | Driver format untuk lapisan tujuan. |
| opsi | ConversionOptions | Opsi untuk prosedur konversi. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Salah satu jalur bernilai `null`. |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| [GisException](../../gisexception/) | Kesalahan membaca atau menulis fitur ke/dari file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Sistem referensi spasial yang ditentukan dalam *options* tidak didukung oleh *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformasi geometri fitur dari sistem referensi spasial sumber ke sistem referensi spasial target gagal. |

### Lihat Juga

* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) {#convert_1}

Mengonversi lapisan ke format yang berbeda.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver, ConversionOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| sourcePath | AbstractPath | Jalur ke lapisan yang akan dikonversi. |
| sourceDriver | FileDriver | Driver format untuk lapisan sumber. |
| destinationPath | AbstractPath | Jalur ke lapisan yang akan dibuat sebagai hasil konversi. |
| destinationDriver | FileDriver | Driver format untuk lapisan tujuan. |
| opsi | ConversionOptions | Opsi untuk prosedur konversi. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Salah satu jalur bernilai `null`. |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| [GisException](../../gisexception/) | Kesalahan membaca atau menulis fitur ke/dari file. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Sistem referensi spasial yang ditentukan dalam *options* tidak didukung oleh *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformasi geometri fitur dari sistem referensi spasial sumber ke sistem referensi spasial target gagal. |

### Lihat Juga

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


