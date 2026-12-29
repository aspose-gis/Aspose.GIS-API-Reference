---
title: "FeaturesSequence.SaveTo"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode FeaturesSequence. Menyimpan urutan fitur ke lapisan"
type: docs
weight: 50
url: /id/net/aspose.gis/featuressequence/saveto/
---
## SaveTo(string, FileDriver) {#saveto_2}

Menyimpan urutan fitur ke lapisan.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| destinationPath | String | Jalur ke lapisan keluaran. |
| destinationDriver | FileDriver | Driver format untuk lapisan keluaran. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Setiap argumen adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan membaca atau menulis fitur ke/dari file. |
| IOException | Terjadi kesalahan I/O. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformasi geometri fitur dari sistem referensi spasial sumber ke sistem referensi spasial target gagal. |

### Lihat Juga

* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver) {#saveto}

Menyimpan urutan fitur ke lapisan.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| destinationPath | AbstractPath | Jalur ke lapisan keluaran. |
| destinationDriver | FileDriver | Driver format untuk lapisan keluaran. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| [GisException](../../gisexception/) | Kesalahan membaca atau menulis fitur ke/dari file. |
| IOException | Terjadi kesalahan I/O. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformasi geometri fitur dari sistem referensi spasial sumber ke sistem referensi spasial target gagal. |

### Lihat Juga

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(string, FileDriver, SavingOptions) {#saveto_3}

Menyimpan urutan fitur ke lapisan.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver, SavingOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| destinationPath | String | Jalur ke lapisan keluaran. |
| destinationDriver | FileDriver | Driver format untuk lapisan keluaran. |
| opsi | SavingOptions | Opsi untuk prosedur penyimpanan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| [GisException](../../gisexception/) | Kesalahan membaca atau menulis fitur ke/dari file. |
| IOException | Terjadi kesalahan I/O. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformasi geometri fitur dari sistem referensi spasial sumber ke sistem referensi spasial target gagal. |
| NotSupportedException | Sistem referensi spasial yang ditentukan dalam *options* tidak didukung oleh *destinationDriver*. |

### Lihat Juga

* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver, SavingOptions) {#saveto_1}

Menyimpan urutan fitur ke lapisan.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver, 
    SavingOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| destinationPath | AbstractPath | Jalur ke lapisan keluaran. |
| destinationDriver | FileDriver | Driver format untuk lapisan keluaran. |
| opsi | SavingOptions | Opsi untuk prosedur penyimpanan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| [GisException](../../gisexception/) | Kesalahan membaca atau menulis fitur ke/dari file. |
| IOException | Terjadi kesalahan I/O. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformasi geometri fitur dari sistem referensi spasial sumber ke sistem referensi spasial target gagal. |
| NotSupportedException | Sistem referensi spasial yang ditentukan dalam *options* tidak didukung oleh *destinationDriver*. |

### Lihat Juga

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


